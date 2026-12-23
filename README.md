using System;
using System.ComponentModel;
using System.Diagnostics;
using System.Drawing;
using System.IO;
using System.Linq;
using System.Reflection;
using System.Runtime.InteropServices;
using System.Threading;
using System.Windows.Forms;
using System.Xml.Serialization;
using Microsoft.Win32;

namespace LiveWallpaper
{
    internal static class Program
    {
        [DllImport("user32.dll", SetLastError = true, CharSet = CharSet.Auto)]
        private static extern uint RegisterWindowMessage(string lpString);

        [DllImport("user32.dll", SetLastError = true)]
        private static extern bool PostMessage(IntPtr hWnd, uint Msg, IntPtr wParam, IntPtr lParam);

        private const int HWND_BROADCAST = 0xffff;
        public static readonly uint WM_SHOWME = RegisterWindowMessage("Local\\LiveWallpaper.ShowWindowMessage.v2");

        [STAThread]
        private static void Main(string[] args)
        {
            try
            {
                int currentPid = Process.GetCurrentProcess().Id;
                foreach (var proc in Process.GetProcessesByName("LiveWallpaper"))
                {
                    if (proc.Id != currentPid)
                    {
                        try { proc.Kill(); } catch { }
                    }
                }
            }
            catch { }

            bool created;
            using (var mutex = new Mutex(true, "Local\\LiveWallpaper.Windows11.v2", out created))
            {
                if (!created)
                {
                    // If already running, notify existing instance to bring its window to front
                    PostMessage((IntPtr)HWND_BROADCAST, WM_SHOWME, IntPtr.Zero, IntPtr.Zero);
                    return;
                }

                Application.EnableVisualStyles();
                Application.SetCompatibleTextRenderingDefault(false);
                Application.Run(new WallpaperForm(args.Any(a => String.Equals(a, "--background", StringComparison.OrdinalIgnoreCase))));
            }
        }
    }

    [XmlRoot("WallpaperSettings")]
    public sealed class WallpaperSettings
    {
        public string Type { get; set; }
        public string Source { get; set; }
        public bool StartWithWindows { get; set; }

        public WallpaperSettings()
        {
            Type = "";
            Source = "";
            StartWithWindows = true;
        }
    }

    internal sealed class WallpaperForm : Form
    {
        private readonly string _settingsPath;
        private readonly NotifyIcon _trayIcon;
        private readonly ToolStripMenuItem _pauseMenuItem;
        private readonly System.Windows.Forms.Timer _attachTimer;
        private readonly Label _status;
        private readonly Label _currentFileLabel;
        private readonly PictureBox _previewBox;
        private readonly CheckBox _startWithWindows;
        private readonly WallpaperSurface _surface;
        private WallpaperSettings _settings;
        private bool _allowClose;
        private bool _backgroundLaunch;
        private bool _paused;

        public WallpaperForm(bool backgroundLaunch)
        {
            _backgroundLaunch = backgroundLaunch;
            string dataDirectory = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData), "LiveWallpaper");
            _settingsPath = Path.Combine(dataDirectory, "settings.xml");
            Directory.CreateDirectory(dataDirectory);
            _settings = LoadSettings();
            _surface = new WallpaperSurface();
            _surface.StatusChanged += SetStatus;

            Text = "Live Wallpaper";
            StartPosition = FormStartPosition.CenterScreen;
            ClientSize = new Size(546, 560);
            MinimumSize = new Size(546, 560);
            FormBorderStyle = FormBorderStyle.FixedDialog;
            MaximizeBox = false;
            BackColor = Color.FromArgb(248, 250, 252);
            Font = new Font("Segoe UI", 9F);
            AllowDrop = true;
            DragEnter += OnDragEnter;
            DragDrop += OnDragDrop;

            Controls.Add(new Label
            {
                Text = "Live Wallpaper",
                Font = new Font("Segoe UI Semibold", 20F, FontStyle.Bold),
                ForeColor = Color.FromArgb(15, 23, 42),
                Location = new Point(24, 18),
                AutoSize = true
            });
            Controls.Add(new Label
            {
                Text = "Set video, animated GIF, or image as your desktop background.",
                ForeColor = Color.FromArgb(100, 116, 139),
                Location = new Point(26, 56),
                AutoSize = true
            });

            // --- DRAG & DROP / UPLOAD CARD ---
            var dropCard = new Panel
            {
                Location = new Point(24, 88),
                Size = new Size(498, 175),
                BackColor = Color.White,
                BorderStyle = BorderStyle.FixedSingle,
                AllowDrop = true
            };
            dropCard.DragEnter += OnDragEnter;
            dropCard.DragDrop += OnDragDrop;

            var dropIcon = new Label
            {
                Text = "📁",
                Font = new Font("Segoe UI Emoji", 20F),
                Location = new Point(0, 10),
                Size = new Size(498, 34),
                TextAlign = ContentAlignment.MiddleCenter
            };
            dropCard.Controls.Add(dropIcon);

            var dropTitle = new Label
            {
                Text = "Drag & Drop your Image, GIF, or Video here",
                Font = new Font("Segoe UI Semibold", 11F, FontStyle.Bold),
                ForeColor = Color.FromArgb(30, 41, 59),
                Location = new Point(0, 45),
                Size = new Size(498, 24),
                TextAlign = ContentAlignment.MiddleCenter
            };
            dropCard.Controls.Add(dropTitle);

            var imageButton = new Button
            {
                Text = "🖼️ Choose Image / GIF",
                Location = new Point(24, 80),
                Size = new Size(218, 44),
                FlatStyle = FlatStyle.Flat,
                BackColor = Color.FromArgb(37, 99, 235),
                ForeColor = Color.White,
                Font = new Font("Segoe UI Semibold", 9.5F, FontStyle.Bold),
                Cursor = Cursors.Hand
            };
            imageButton.FlatAppearance.BorderSize = 0;
            imageButton.Click += delegate { ChooseWallpaper("image"); };
            dropCard.Controls.Add(imageButton);

            var videoButton = new Button
            {
                Text = "🎬 Choose Video",
                Location = new Point(256, 80),
                Size = new Size(218, 44),
                FlatStyle = FlatStyle.Flat,
                BackColor = Color.FromArgb(13, 148, 136),
                ForeColor = Color.White,
                Font = new Font("Segoe UI Semibold", 9.5F, FontStyle.Bold),
                Cursor = Cursors.Hand
            };
            videoButton.FlatAppearance.BorderSize = 0;
            videoButton.Click += delegate { ChooseWallpaper("video"); };
            dropCard.Controls.Add(videoButton);

            var dropHint = new Label
            {
                Text = "Supports MP4, MKV, WebM, PNG, JPG, GIF, BMP",
                Font = new Font("Segoe UI", 8F),
                ForeColor = Color.FromArgb(148, 163, 184),
                Location = new Point(0, 135),
                Size = new Size(498, 20),
                TextAlign = ContentAlignment.MiddleCenter
            };
            dropCard.Controls.Add(dropHint);
            Controls.Add(dropCard);

            // --- CURRENT ACTIVE WALLPAPER PREVIEW CARD ---
            var previewCard = new Panel
            {
                Location = new Point(24, 276),
                Size = new Size(498, 105),
                BackColor = Color.White,
                BorderStyle = BorderStyle.FixedSingle
            };

            _previewBox = new PictureBox
            {
                Location = new Point(14, 14),
                Size = new Size(105, 75),
                BackColor = Color.FromArgb(15, 23, 42),
                SizeMode = PictureBoxSizeMode.Zoom,
                BorderStyle = BorderStyle.FixedSingle
            };
            previewCard.Controls.Add(_previewBox);

            var previewHeader = new Label
            {
                Text = "CURRENT WALLPAPER",
                Font = new Font("Segoe UI", 8F, FontStyle.Bold),
                ForeColor = Color.FromArgb(100, 116, 139),
                Location = new Point(132, 14),
                AutoSize = true
            };
            previewCard.Controls.Add(previewHeader);

            _currentFileLabel = new Label
            {
                Text = "No wallpaper selected yet.",
                Font = new Font("Segoe UI Semibold", 10F, FontStyle.Bold),
                ForeColor = Color.FromArgb(15, 23, 42),
                Location = new Point(132, 34),
                Size = new Size(350, 24),
                AutoEllipsis = true
            };
            previewCard.Controls.Add(_currentFileLabel);

            _status = new Label
            {
                Text = "Drop a file or click Choose Image/Video to begin.",
                Font = new Font("Segoe UI", 8.5F),
                ForeColor = Color.FromArgb(5, 150, 105),
                Location = new Point(132, 62),
                Size = new Size(350, 32),
                AutoEllipsis = true
            };
            previewCard.Controls.Add(_status);
            Controls.Add(previewCard);

            // --- OPTIONS ---
            _startWithWindows = new CheckBox
            {
                Text = "Start automatically with Windows (Auto-run on boot)",
                Checked = _settings.StartWithWindows,
                AutoSize = true,
                Location = new Point(28, 396),
                Font = new Font("Segoe UI", 9.5F),
                ForeColor = Color.FromArgb(30, 41, 59)
            };
            _startWithWindows.CheckedChanged += StartWithWindowsChanged;
            Controls.Add(_startWithWindows);

            Controls.Add(new Label
            {
                Text = "Ensures your wallpaper stays active after reboot and resumes after sleep.",
                ForeColor = Color.FromArgb(100, 116, 139),
                Location = new Point(48, 422),
                Font = new Font("Segoe UI", 8.5F),
                AutoSize = true
            });

            // --- ACTION BUTTONS ---
            var doneButton = new Button
            {
                Text = "✓ Done — Run in Background",
                Location = new Point(24, 465),
                Size = new Size(330, 45),
                FlatStyle = FlatStyle.Flat,
                BackColor = Color.FromArgb(37, 99, 235),
                ForeColor = Color.White,
                Font = new Font("Segoe UI Semibold", 10F, FontStyle.Bold),
                Cursor = Cursors.Hand
            };
            doneButton.FlatAppearance.BorderSize = 0;
            doneButton.Click += delegate { Hide(); };
            Controls.Add(doneButton);

            var pauseButton = new Button
            {
                Text = "Pause / Resume",
                Location = new Point(366, 465),
                Size = new Size(156, 45),
                FlatStyle = FlatStyle.Flat,
                BackColor = Color.FromArgb(241, 245, 249),
                ForeColor = Color.FromArgb(30, 41, 59),
                Font = new Font("Segoe UI Semibold", 9.5F, FontStyle.Bold),
                Cursor = Cursors.Hand
            };
            pauseButton.FlatAppearance.BorderSize = 1;
            pauseButton.FlatAppearance.BorderColor = Color.FromArgb(203, 213, 225);
            pauseButton.Click += delegate { TogglePause(); };
            Controls.Add(pauseButton);

            var menu = new ContextMenuStrip();
            var openMenuItem = new ToolStripMenuItem("Open Live Wallpaper");
            openMenuItem.Click += delegate { ShowWindow(); };
            _pauseMenuItem = new ToolStripMenuItem("Pause wallpaper");
            _pauseMenuItem.Click += delegate { TogglePause(); };
            var exitMenuItem = new ToolStripMenuItem("Exit");
            exitMenuItem.Click += delegate { ExitApplication(); };
            menu.Items.Add(openMenuItem);
            menu.Items.Add(_pauseMenuItem);
            menu.Items.Add(new ToolStripSeparator());
            menu.Items.Add(exitMenuItem);

            _trayIcon = new NotifyIcon
            {
                Icon = SystemIcons.Application,
                Text = "Live Wallpaper",
                ContextMenuStrip = menu,
                Visible = true
            };
            _trayIcon.DoubleClick += delegate { ShowWindow(); };

            _attachTimer = new System.Windows.Forms.Timer { Interval = 3000 };
            _attachTimer.Tick += delegate { _surface.RefreshDesktopParent(); };
            _attachTimer.Start();

            FormClosing += OnFormClosing;
            Load += OnLoaded;
            Microsoft.Win32.SystemEvents.PowerModeChanged += OnPowerModeChanged;
        }

        private void OnDragEnter(object sender, DragEventArgs e)
        {
            if (e.Data.GetDataPresent(DataFormats.FileDrop))
                e.Effect = DragDropEffects.Copy;
            else
                e.Effect = DragDropEffects.None;
        }

        private void OnDragDrop(object sender, DragEventArgs e)
        {
            try
            {
                string[] files = (string[])e.Data.GetData(DataFormats.FileDrop);
                if (files != null && files.Length > 0)
                {
                    ApplyFile(files[0]);
                }
            }
            catch (Exception ex)
            {
                MessageBox.Show(this, "Could not load file: " + ex.Message, "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void ApplyFile(string filePath)
        {
            if (!File.Exists(filePath))
            {
                MessageBox.Show(this, "File not found: " + filePath, "File Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            string ext = Path.GetExtension(filePath).ToLowerInvariant();
            string[] videoExts = { ".mp4", ".wmv", ".avi", ".m4v", ".mkv", ".mov", ".webm" };
            string[] imageExts = { ".png", ".jpg", ".jpeg", ".bmp", ".gif" };

            string type;
            if (videoExts.Contains(ext))
                type = "video";
            else if (imageExts.Contains(ext))
                type = "image";
            else
            {
                MessageBox.Show(this, "Unsupported format (" + ext + "). Please choose an image (PNG, JPG, GIF, BMP) or video (MP4, MKV, WebM, AVI).",
                    "Unsupported File", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            _settings.Type = type;
            _settings.Source = filePath;
            SaveSettings();
            UpdatePreview();
            StartWallpaper();
        }

        private void UpdatePreview()
        {
            if (InvokeRequired)
            {
                BeginInvoke((MethodInvoker)UpdatePreview);
                return;
            }

            if (String.IsNullOrEmpty(_settings.Source) || !File.Exists(_settings.Source))
            {
                _currentFileLabel.Text = "No wallpaper selected yet.";
                if (_previewBox.Image != null)
                {
                    var old = _previewBox.Image;
                    _previewBox.Image = null;
                    old.Dispose();
                }
                return;
            }

            _currentFileLabel.Text = Path.GetFileName(_settings.Source);
            if (String.Equals(_settings.Type, "image", StringComparison.OrdinalIgnoreCase))
            {
                try
                {
                    using (var fs = new FileStream(_settings.Source, FileMode.Open, FileAccess.Read))
                    using (var ms = new MemoryStream())
                    {
                        fs.CopyTo(ms);
                        ms.Position = 0;
                        var old = _previewBox.Image;
                        _previewBox.Image = Image.FromStream(ms);
                        if (old != null) old.Dispose();
                    }
                }
                catch
                {
                    _previewBox.Image = null;
                }
            }
            else
            {
                if (_previewBox.Image != null)
                {
                    var old = _previewBox.Image;
                    _previewBox.Image = null;
                    old.Dispose();
                }
                _currentFileLabel.Text = "🎬 " + Path.GetFileName(_settings.Source);
            }
        }

        private void OnLoaded(object sender, EventArgs e)
        {
            try
            {
                SetStartup(_settings.StartWithWindows);
            }
            catch { }

            UpdatePreview();

            bool isLocalWallpaper = String.Equals(_settings.Type, "video", StringComparison.OrdinalIgnoreCase) ||
                String.Equals(_settings.Type, "image", StringComparison.OrdinalIgnoreCase);
            bool hasWallpaper = isLocalWallpaper && !String.IsNullOrEmpty(_settings.Source) && File.Exists(_settings.Source);
            if (hasWallpaper)
            {
                try
                {
                    _surface.Apply(_settings.Type, _settings.Source);
                }
                catch (Exception exception)
                {
                    SetStatus("Couldn't start wallpaper: " + exception.Message);
                    if (_backgroundLaunch)
                        ShowWindow();
                }
            }
            else
            {
                if (String.Equals(_settings.Type, "web", StringComparison.OrdinalIgnoreCase))
                    SetStatus("Webpage wallpapers aren't supported. Choose a video or image instead.");
                else if (!String.IsNullOrEmpty(_settings.Source))
                    SetStatus("The saved wallpaper file is unavailable. Choose it again.");
                else
                    SetStatus("Choose an image, GIF, or video to start.");

                if (_backgroundLaunch)
                    ShowWindow();
                return;
            }

            if (_backgroundLaunch)
                BeginInvoke((MethodInvoker)delegate { Hide(); });
        }

        private void ChooseWallpaper(string type)
        {
            using (var dialog = new OpenFileDialog())
            {
                dialog.Title = type == "video" ? "Choose a video wallpaper" : "Choose an image or animated GIF";
                dialog.CheckFileExists = true;
                dialog.Multiselect = false;
                dialog.Filter = type == "video"
                    ? "Video files (*.mp4;*.wmv;*.avi;*.m4v;*.mkv;*.mov;*.webm)|*.mp4;*.wmv;*.avi;*.m4v;*.mkv;*.mov;*.webm|All files (*.*)|*.*"
                    : "Image files (*.png;*.jpg;*.jpeg;*.bmp;*.gif)|*.png;*.jpg;*.jpeg;*.bmp;*.gif|All files (*.*)|*.*";

                if (dialog.ShowDialog(this) == DialogResult.OK)
                {
                    ApplyFile(dialog.FileName);
                }
            }
        }

        private void StartWallpaper()
        {
            try
            {
                _paused = false;
                _pauseMenuItem.Text = "Pause wallpaper";
                _surface.Apply(_settings.Type, _settings.Source);
            }
            catch (Exception exception)
            {
                SetStatus("Couldn't start wallpaper.");
                MessageBox.Show(this, exception.Message, "Wallpaper could not be started",
                    MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void StartWithWindowsChanged(object sender, EventArgs e)
        {
            _settings.StartWithWindows = _startWithWindows.Checked;
            SaveSettings();
            try
            {
                SetStartup(_startWithWindows.Checked);
            }
            catch (Exception exception)
            {
                _startWithWindows.CheckedChanged -= StartWithWindowsChanged;
                _startWithWindows.Checked = !_settings.StartWithWindows;
                _startWithWindows.CheckedChanged += StartWithWindowsChanged;
                _settings.StartWithWindows = _startWithWindows.Checked;
                SaveSettings();
                MessageBox.Show(this, exception.Message, "Unable to update startup setting",
                    MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void TogglePause()
        {
            _paused = !_paused;
            _surface.SetPaused(_paused);
            _pauseMenuItem.Text = _paused ? "Resume wallpaper" : "Pause wallpaper";
            SetStatus(_paused ? "Wallpaper paused." : "Wallpaper is running.");
        }

        private void OnPowerModeChanged(object sender, Microsoft.Win32.PowerModeChangedEventArgs e)
        {
            if (e.Mode == Microsoft.Win32.PowerModes.Resume)
                BeginInvoke((MethodInvoker)delegate { _surface.RefreshDesktopParent(); });
        }

        protected override void WndProc(ref Message m)
        {
            if (m.Msg == (int)Program.WM_SHOWME)
            {
                ShowWindow();
            }
            base.WndProc(ref m);
        }

        private void ShowWindow()
        {
            Show();
            WindowState = FormWindowState.Normal;
            BringToFront();
            Activate();
        }

        private void SetStatus(string text)
        {
            if (IsDisposed)
                return;
            if (InvokeRequired)
            {
                BeginInvoke((MethodInvoker)delegate { SetStatus(text); });
                return;
            }

            _status.Text = text;
            if (text.StartsWith("Couldn't", StringComparison.OrdinalIgnoreCase) ||
                text.StartsWith("Could not", StringComparison.OrdinalIgnoreCase))
                _trayIcon.ShowBalloonTip(5000, "Live Wallpaper", text, ToolTipIcon.Error);
        }

        private void OnFormClosing(object sender, FormClosingEventArgs e)
        {
            if (!_allowClose && e.CloseReason == CloseReason.UserClosing)
            {
                e.Cancel = true;
                Hide();
                return;
            }

            Microsoft.Win32.SystemEvents.PowerModeChanged -= OnPowerModeChanged;
            _attachTimer.Stop();
            _trayIcon.Visible = false;
            _surface.Dispose();
        }

        private void ExitApplication()
        {
            _allowClose = true;
            Close();
            Application.Exit();
        }

        private WallpaperSettings LoadSettings()
        {
            if (!File.Exists(_settingsPath))
                return new WallpaperSettings();

            try
            {
                using (var stream = File.OpenRead(_settingsPath))
                    return (WallpaperSettings)new XmlSerializer(typeof(WallpaperSettings)).Deserialize(stream);
            }
            catch (InvalidOperationException exception)
            {
                MessageBox.Show("Saved settings could not be read: " + exception.Message,
                    "Live Wallpaper settings", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return new WallpaperSettings();
            }
        }

        private void SaveSettings()
        {
            using (var stream = File.Create(_settingsPath))
                new XmlSerializer(typeof(WallpaperSettings)).Serialize(stream, _settings);
        }

        private static void SetStartup(bool enabled)
        {
            const string runKey = @"Software\Microsoft\Windows\CurrentVersion\Run";
            using (var key = Registry.CurrentUser.OpenSubKey(runKey, true))
            {
                if (key == null)
                    throw new InvalidOperationException("The Windows startup registry key is unavailable.");

                if (enabled)
                    key.SetValue("LiveWallpaper", "\"" + Application.ExecutablePath + "\" --background");
                else
                    key.DeleteValue("LiveWallpaper", false);
            }
        }
    }

    internal sealed class WallpaperSurface : IDisposable
    {
        [StructLayout(LayoutKind.Sequential)]
        private struct RECT
        {
            public int Left;
            public int Top;
            public int Right;
            public int Bottom;
        }

        private const uint SmtoNormal = 0;
        private const int GwlStyle = -16;
        private const int GwlExStyle = -20;
        private const int WsChild = 0x40000000;
        private const int WsPopup = unchecked((int)0x80000000);
        private const int WsVisible = 0x10000000;
        private const int WsExAppWindow = 0x00040000;
        private const int WsExToolWindow = 0x00000080;
        private const uint SwpNoZOrder = 0x0004;
        private const uint SwpNoActivate = 0x0010;
        private const uint SwpFrameChanged = 0x0020;
        private const uint SwpShowWindow = 0x0040;

        private WallpaperHostWindow _window;
        private WindowsMediaPlayerControl _video;
        private IntPtr _desktopParent;
        private bool _paused;

        public event Action<string> StatusChanged;

        public void Apply(string type, string source)
        {
            StopWallpaper();
            if (!File.Exists(source))
                throw new FileNotFoundException("The selected wallpaper file no longer exists.", source);

            bool isVideo = String.Equals(type, "video", StringComparison.OrdinalIgnoreCase);
            if (!isVideo && !String.Equals(type, "image", StringComparison.OrdinalIgnoreCase))
                throw new NotSupportedException("Choose a local video, image, or animated GIF.");

            Rectangle bounds = SystemInformation.VirtualScreen;
            var window = new WallpaperHostWindow
            {
                BackColor = Color.Black,
                FormBorderStyle = FormBorderStyle.None,
                ShowInTaskbar = false,
                StartPosition = FormStartPosition.Manual,
                Location = new Point(-32000, -32000),
                Size = new Size(bounds.Width, bounds.Height)
            };

            if (isVideo)
            {
                _video = new WindowsMediaPlayerControl { Dock = DockStyle.Fill };
                window.Controls.Add(_video);
            }
            else
            {
                var picture = new PictureBox
                {
                    Image = Image.FromFile(source),
                    BackColor = Color.Black,
                    Dock = DockStyle.Fill,
                    SizeMode = PictureBoxSizeMode.Zoom
                };
                window.Controls.Add(picture);
            }

            _window = window;
            try
            {
                window.Show();
                AttachToDesktop();
                if (_video != null)
                    _video.Play(source);
                RaiseStatus("Wallpaper is running.");
            }
            catch
            {
                StopWallpaper();
                throw;
            }
        }

        public void RefreshDesktopParent()
        {
            if (_window == null || !_window.IsHandleCreated || !IsWindow(_window.Handle))
                return;

            IntPtr currentParent = GetParent(_window.Handle);
            IntPtr targetParent = DesktopWindow.FindWallpaperWorker();
            if (targetParent != IntPtr.Zero && currentParent != targetParent)
            {
                TryAttachToDesktop();
            }
        }

        public void SetPaused(bool paused)
        {
            _paused = paused;
            if (_video != null)
                _video.SetPaused(paused);
            if (_window != null && _window.IsHandleCreated)
                ShowWindow(_window.Handle, paused ? 0 : 8);
        }

        private void AttachToDesktop()
        {
            IntPtr parent = DesktopWindow.FindWallpaperWorker();
            if (parent == IntPtr.Zero)
                throw new Win32Exception("Could not find the Windows desktop surface.");

            IntPtr handle = _window.Handle;
            ClearLastError(0);
            IntPtr previousParent = SetParent(handle, parent);
            int parentError = Marshal.GetLastWin32Error();
            if (previousParent == IntPtr.Zero && parentError != 0)
                throw new Win32Exception(parentError, "Windows could not attach the wallpaper to the desktop.");

            int style = GetWindowLong(handle, GwlStyle);
            SetWindowLongChecked(handle, GwlStyle, (style & ~WsPopup) | WsChild | WsVisible);
            int exStyle = GetWindowLong(handle, GwlExStyle);
            SetWindowLongChecked(handle, GwlExStyle, (exStyle & ~WsExAppWindow) | WsExToolWindow);

            Rectangle bounds = SystemInformation.VirtualScreen;
            if (!SetWindowPos(handle, IntPtr.Zero, bounds.X, bounds.Y, bounds.Width, bounds.Height,
                SwpNoZOrder | SwpNoActivate | SwpFrameChanged | SwpShowWindow))
                throw new Win32Exception(Marshal.GetLastWin32Error(), "Windows could not size the wallpaper window.");

            _desktopParent = parent;
            ShowWindow(handle, _paused ? 0 : 8);
        }

        private static void SetWindowLongChecked(IntPtr window, int index, int value)
        {
            ClearLastError(0);
            int previous = SetWindowLong(window, index, value);
            int error = Marshal.GetLastWin32Error();
            if (previous == 0 && error != 0)
                throw new Win32Exception(error, "Windows could not update the wallpaper window style.");
        }

        private void TryAttachToDesktop()
        {
            try
            {
                AttachToDesktop();
            }
            catch (Win32Exception exception)
            {
                StopWallpaper();
                RaiseStatus("Could not attach wallpaper to the desktop: " + exception.Message);
            }
        }

        private void StopWallpaper()
        {
            if (_video != null)
            {
                _video.Stop();
                _video = null;
            }

            if (_window != null)
            {
                _window.Close();
                _window.Dispose();
                _window = null;
            }

            _desktopParent = IntPtr.Zero;
        }

        private void RaiseStatus(string message)
        {
            Action<string> handler = StatusChanged;
            if (handler != null)
                handler(message);
        }

        public void Dispose()
        {
            StopWallpaper();
        }

        private sealed class DesktopWindow
        {
            public static IntPtr FindWallpaperWorker()
            {
                IntPtr progman = FindWindow("Progman", null);
                if (progman != IntPtr.Zero)
                {
                    IntPtr result;
                    SendMessageTimeout(progman, 0x052C, new IntPtr(0xD), new IntPtr(1),
                        SmtoNormal, 1000, out result);
                    SendMessageTimeout(progman, 0x052C, IntPtr.Zero, IntPtr.Zero,
                        SmtoNormal, 1000, out result);
                }

                IntPtr workerW = IntPtr.Zero;

                EnumWindows(delegate (IntPtr hwnd, IntPtr lParam)
                {
                    IntPtr shellView = FindWindowEx(hwnd, IntPtr.Zero, "SHELLDLL_DefView", null);
                    if (shellView != IntPtr.Zero)
                    {
                        workerW = FindWindowEx(IntPtr.Zero, hwnd, "WorkerW", null);
                    }
                    return true;
                }, IntPtr.Zero);

                if (workerW != IntPtr.Zero)
                    return workerW;

                if (progman != IntPtr.Zero)
                {
                    workerW = FindWindowEx(IntPtr.Zero, progman, "WorkerW", null);
                    if (workerW != IntPtr.Zero)
                        return workerW;
                }

                return progman != IntPtr.Zero ? progman : IntPtr.Zero;
            }
        }

        private delegate bool EnumWindowsProc(IntPtr window, IntPtr state);

        [DllImport("user32.dll")]
        private static extern IntPtr GetParent(IntPtr hWnd);
        [DllImport("user32.dll", CharSet = CharSet.Auto)]
        private static extern IntPtr FindWindow(string className, string windowName);
        [DllImport("user32.dll", CharSet = CharSet.Auto)]
        private static extern IntPtr FindWindowEx(IntPtr parent, IntPtr childAfter, string className, string windowName);
        [DllImport("user32.dll")]
        private static extern bool EnumWindows(EnumWindowsProc callback, IntPtr state);
        [DllImport("user32.dll")]
        private static extern bool GetWindowRect(IntPtr window, out RECT rect);
        [DllImport("user32.dll", SetLastError = true)]
        private static extern IntPtr SetParent(IntPtr child, IntPtr newParent);
        [DllImport("kernel32.dll", EntryPoint = "SetLastError", SetLastError = true)]
        private static extern void ClearLastError(uint errorCode);
        [DllImport("user32.dll", EntryPoint = "GetWindowLong", SetLastError = true)]
        private static extern int GetWindowLong(IntPtr window, int index);
        [DllImport("user32.dll", EntryPoint = "SetWindowLong", SetLastError = true)]
        private static extern int SetWindowLong(IntPtr window, int index, int value);
        [DllImport("user32.dll", SetLastError = true)]
        private static extern bool SetWindowPos(IntPtr window, IntPtr insertAfter, int x, int y,
            int width, int height, uint flags);
        [DllImport("user32.dll")]
        private static extern bool ShowWindow(IntPtr window, int command);
        [DllImport("user32.dll")]
        private static extern bool IsWindow(IntPtr window);
        [DllImport("user32.dll", SetLastError = true)]
        private static extern IntPtr SendMessageTimeout(IntPtr window, uint message, IntPtr wParam,
            IntPtr lParam, uint flags, uint timeout, out IntPtr result);
    }

    internal sealed class WallpaperHostWindow : Form
    {
        protected override bool ShowWithoutActivation
        {
            get { return true; }
        }
    }

    internal sealed class WindowsMediaPlayerControl : AxHost
    {
        private const string PlayerClsid = "6BF52A52-394A-11D3-B153-00C04F79FAA6";
        private object _player;

        public WindowsMediaPlayerControl() : base(PlayerClsid)
        {
            BackColor = Color.Black;
        }

        public void Play(string path)
        {
            try
            {
                _player = GetOcx();
                if (_player == null)
                    throw new InvalidOperationException("Windows Media Player ActiveX component could not be loaded.");

                object settings = GetComProperty(_player, "settings");
                SetComProperty(settings, "autoStart", true);
                SetComProperty(settings, "mute", true);
                SetComProperty(settings, "volume", 0);
                InvokeComMethod(settings, "setMode", "loop", true);

                SetComProperty(_player, "uiMode", "none");
                SetComProperty(_player, "stretchToFit", true);
                SetComProperty(_player, "enableContextMenu", false);
                SetComProperty(_player, "URL", path);
                InvokeComMethod(GetComProperty(_player, "controls"), "play");
            }
            catch (Exception ex)
            {
                throw new InvalidOperationException("Video error: " + ex.Message, ex);
            }
        }

        public void SetPaused(bool paused)
        {
            if (_player == null)
                return;
            object controls = GetComProperty(_player, "controls");
            InvokeComMethod(controls, paused ? "pause" : "play");
        }

        public void Stop()
        {
            if (_player == null)
                return;
            try
            {
                InvokeComMethod(GetComProperty(_player, "controls"), "stop");
            }
            catch (COMException) { }
            _player = null;
        }

        private static object GetComProperty(object target, string name)
        {
            return target.GetType().InvokeMember(name, BindingFlags.GetProperty, null, target, null);
        }

        private static void SetComProperty(object target, string name, object value)
        {
            target.GetType().InvokeMember(name, BindingFlags.SetProperty, null, target, new[] { value });
        }

        private static void InvokeComMethod(object target, string name, params object[] arguments)
        {
            target.GetType().InvokeMember(name, BindingFlags.InvokeMethod, null, target, arguments);
        }
    }
}
using System;
using System.ComponentModel;
using System.Diagnostics;
using System.Drawing;
using System.IO;
using System.Linq;
using System.Reflection;
using System.Runtime.InteropServices;
using System.Threading;
using System.Windows.Forms;
using System.Xml.Serialization;
using Microsoft.Win32;

namespace LiveWallpaper
{
    internal static class Program
    {
        [DllImport("user32.dll", SetLastError = true, CharSet = CharSet.Auto)]
        private static extern uint RegisterWindowMessage(string lpString);

        [DllImport("user32.dll", SetLastError = true)]
        private static extern bool PostMessage(IntPtr hWnd, uint Msg, IntPtr wParam, IntPtr lParam);

        private const int HWND_BROADCAST = 0xffff;
        public static readonly uint WM_SHOWME = RegisterWindowMessage("Local\\LiveWallpaper.ShowWindowMessage.v2");

        [STAThread]
        private static void Main(string[] args)
        {
            try
            {
                int currentPid = Process.GetCurrentProcess().Id;
                foreach (var proc in Process.GetProcessesByName("LiveWallpaper"))
                {
                    if (proc.Id != currentPid)
                    {
                        try { proc.Kill(); } catch { }
                    }
                }
            }
            catch { }

            bool created;
            using (var mutex = new Mutex(true, "Local\\LiveWallpaper.Windows11.v2", out created))
            {
                if (!created)
                {
                    // If already running, notify existing instance to bring its window to front
                    PostMessage((IntPtr)HWND_BROADCAST, WM_SHOWME, IntPtr.Zero, IntPtr.Zero);
                    return;
                }

                Application.EnableVisualStyles();
                Application.SetCompatibleTextRenderingDefault(false);
                Application.Run(new WallpaperForm(args.Any(a => String.Equals(a, "--background", StringComparison.OrdinalIgnoreCase))));
            }
        }
    }

    [XmlRoot("WallpaperSettings")]
    public sealed class WallpaperSettings
    {
        public string Type { get; set; }
        public string Source { get; set; }
        public bool StartWithWindows { get; set; }

        public WallpaperSettings()
        {
            Type = "";
            Source = "";
            StartWithWindows = true;
        }
    }

    internal sealed class WallpaperForm : Form
    {
        private readonly string _settingsPath;
        private readonly NotifyIcon _trayIcon;
        private readonly ToolStripMenuItem _pauseMenuItem;
        private readonly System.Windows.Forms.Timer _attachTimer;
        private readonly Label _status;
        private readonly Label _currentFileLabel;
        private readonly PictureBox _previewBox;
        private readonly CheckBox _startWithWindows;
        private readonly WallpaperSurface _surface;
        private WallpaperSettings _settings;
        private bool _allowClose;
        private bool _backgroundLaunch;
        private bool _paused;

        public WallpaperForm(bool backgroundLaunch)
        {
            _backgroundLaunch = backgroundLaunch;
            string dataDirectory = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData), "LiveWallpaper");
            _settingsPath = Path.Combine(dataDirectory, "settings.xml");
            Directory.CreateDirectory(dataDirectory);
            _settings = LoadSettings();
            _surface = new WallpaperSurface();
            _surface.StatusChanged += SetStatus;

            Text = "Live Wallpaper";
            StartPosition = FormStartPosition.CenterScreen;
            ClientSize = new Size(546, 560);
            MinimumSize = new Size(546, 560);
            FormBorderStyle = FormBorderStyle.FixedDialog;
            MaximizeBox = false;
            BackColor = Color.FromArgb(248, 250, 252);
            Font = new Font("Segoe UI", 9F);
            AllowDrop = true;
            DragEnter += OnDragEnter;
            DragDrop += OnDragDrop;

            Controls.Add(new Label
            {
                Text = "Live Wallpaper",
                Font = new Font("Segoe UI Semibold", 20F, FontStyle.Bold),
                ForeColor = Color.FromArgb(15, 23, 42),
                Location = new Point(24, 18),
                AutoSize = true
            });
            Controls.Add(new Label
            {
                Text = "Set video, animated GIF, or image as your desktop background.",
                ForeColor = Color.FromArgb(100, 116, 139),
                Location = new Point(26, 56),
                AutoSize = true
            });

            // --- DRAG & DROP / UPLOAD CARD ---
            var dropCard = new Panel
            {
                Location = new Point(24, 88),
                Size = new Size(498, 175),
                BackColor = Color.White,
                BorderStyle = BorderStyle.FixedSingle,
                AllowDrop = true
            };
            dropCard.DragEnter += OnDragEnter;
            dropCard.DragDrop += OnDragDrop;

            var dropIcon = new Label
            {
                Text = "📁",
                Font = new Font("Segoe UI Emoji", 20F),
                Location = new Point(0, 10),
                Size = new Size(498, 34),
                TextAlign = ContentAlignment.MiddleCenter
            };
            dropCard.Controls.Add(dropIcon);

            var dropTitle = new Label
            {
                Text = "Drag & Drop your Image, GIF, or Video here",
                Font = new Font("Segoe UI Semibold", 11F, FontStyle.Bold),
                ForeColor = Color.FromArgb(30, 41, 59),
                Location = new Point(0, 45),
                Size = new Size(498, 24),
                TextAlign = ContentAlignment.MiddleCenter
            };
            dropCard.Controls.Add(dropTitle);

            var imageButton = new Button
            {
                Text = "🖼️ Choose Image / GIF",
                Location = new Point(24, 80),
                Size = new Size(218, 44),
                FlatStyle = FlatStyle.Flat,
                BackColor = Color.FromArgb(37, 99, 235),
                ForeColor = Color.White,
                Font = new Font("Segoe UI Semibold", 9.5F, FontStyle.Bold),
                Cursor = Cursors.Hand
            };
            imageButton.FlatAppearance.BorderSize = 0;
            imageButton.Click += delegate { ChooseWallpaper("image"); };
            dropCard.Controls.Add(imageButton);

            var videoButton = new Button
            {
                Text = "🎬 Choose Video",
                Location = new Point(256, 80),
                Size = new Size(218, 44),
                FlatStyle = FlatStyle.Flat,
                BackColor = Color.FromArgb(13, 148, 136),
                ForeColor = Color.White,
                Font = new Font("Segoe UI Semibold", 9.5F, FontStyle.Bold),
                Cursor = Cursors.Hand
            };
            videoButton.FlatAppearance.BorderSize = 0;
            videoButton.Click += delegate { ChooseWallpaper("video"); };
            dropCard.Controls.Add(videoButton);

            var dropHint = new Label
            {
                Text = "Supports MP4, MKV, WebM, PNG, JPG, GIF, BMP",
                Font = new Font("Segoe UI", 8F),
                ForeColor = Color.FromArgb(148, 163, 184),
                Location = new Point(0, 135),
                Size = new Size(498, 20),
                TextAlign = ContentAlignment.MiddleCenter
            };
            dropCard.Controls.Add(dropHint);
            Controls.Add(dropCard);

            // --- CURRENT ACTIVE WALLPAPER PREVIEW CARD ---
            var previewCard = new Panel
            {
                Location = new Point(24, 276),
                Size = new Size(498, 105),
                BackColor = Color.White,
                BorderStyle = BorderStyle.FixedSingle
            };

            _previewBox = new PictureBox
            {
                Location = new Point(14, 14),
                Size = new Size(105, 75),
                BackColor = Color.FromArgb(15, 23, 42),
                SizeMode = PictureBoxSizeMode.Zoom,
                BorderStyle = BorderStyle.FixedSingle
            };
            previewCard.Controls.Add(_previewBox);

            var previewHeader = new Label
            {
                Text = "CURRENT WALLPAPER",
                Font = new Font("Segoe UI", 8F, FontStyle.Bold),
                ForeColor = Color.FromArgb(100, 116, 139),
                Location = new Point(132, 14),
                AutoSize = true
            };
            previewCard.Controls.Add(previewHeader);

            _currentFileLabel = new Label
            {
                Text = "No wallpaper selected yet.",
                Font = new Font("Segoe UI Semibold", 10F, FontStyle.Bold),
                ForeColor = Color.FromArgb(15, 23, 42),
                Location = new Point(132, 34),
                Size = new Size(350, 24),
                AutoEllipsis = true
            };
            previewCard.Controls.Add(_currentFileLabel);

            _status = new Label
            {
                Text = "Drop a file or click Choose Image/Video to begin.",
                Font = new Font("Segoe UI", 8.5F),
                ForeColor = Color.FromArgb(5, 150, 105),
                Location = new Point(132, 62),
                Size = new Size(350, 32),
                AutoEllipsis = true
            };
            previewCard.Controls.Add(_status);
            Controls.Add(previewCard);

            // --- OPTIONS ---
            _startWithWindows = new CheckBox
            {
                Text = "Start automatically with Windows (Auto-run on boot)",
                Checked = _settings.StartWithWindows,
                AutoSize = true,
                Location = new Point(28, 396),
                Font = new Font("Segoe UI", 9.5F),
                ForeColor = Color.FromArgb(30, 41, 59)
            };
            _startWithWindows.CheckedChanged += StartWithWindowsChanged;
            Controls.Add(_startWithWindows);

            Controls.Add(new Label
            {
                Text = "Ensures your wallpaper stays active after reboot and resumes after sleep.",
                ForeColor = Color.FromArgb(100, 116, 139),
                Location = new Point(48, 422),
                Font = new Font("Segoe UI", 8.5F),
                AutoSize = true
            });

            // --- ACTION BUTTONS ---
            var doneButton = new Button
            {
                Text = "✓ Done — Run in Background",
                Location = new Point(24, 465),
                Size = new Size(330, 45),
                FlatStyle = FlatStyle.Flat,
                BackColor = Color.FromArgb(37, 99, 235),
                ForeColor = Color.White,
                Font = new Font("Segoe UI Semibold", 10F, FontStyle.Bold),
                Cursor = Cursors.Hand
            };
            doneButton.FlatAppearance.BorderSize = 0;
            doneButton.Click += delegate { Hide(); };
            Controls.Add(doneButton);

            var pauseButton = new Button
            {
                Text = "Pause / Resume",
                Location = new Point(366, 465),
                Size = new Size(156, 45),
                FlatStyle = FlatStyle.Flat,
                BackColor = Color.FromArgb(241, 245, 249),
                ForeColor = Color.FromArgb(30, 41, 59),
                Font = new Font("Segoe UI Semibold", 9.5F, FontStyle.Bold),
                Cursor = Cursors.Hand
            };
            pauseButton.FlatAppearance.BorderSize = 1;
            pauseButton.FlatAppearance.BorderColor = Color.FromArgb(203, 213, 225);
            pauseButton.Click += delegate { TogglePause(); };
            Controls.Add(pauseButton);

            var menu = new ContextMenuStrip();
            var openMenuItem = new ToolStripMenuItem("Open Live Wallpaper");
            openMenuItem.Click += delegate { ShowWindow(); };
            _pauseMenuItem = new ToolStripMenuItem("Pause wallpaper");
            _pauseMenuItem.Click += delegate { TogglePause(); };
            var exitMenuItem = new ToolStripMenuItem("Exit");
            exitMenuItem.Click += delegate { ExitApplication(); };
            menu.Items.Add(openMenuItem);
            menu.Items.Add(_pauseMenuItem);
            menu.Items.Add(new ToolStripSeparator());
            menu.Items.Add(exitMenuItem);

            _trayIcon = new NotifyIcon
            {
                Icon = SystemIcons.Application,
                Text = "Live Wallpaper",
                ContextMenuStrip = menu,
                Visible = true
            };
            _trayIcon.DoubleClick += delegate { ShowWindow(); };

            _attachTimer = new System.Windows.Forms.Timer { Interval = 3000 };
            _attachTimer.Tick += delegate { _surface.RefreshDesktopParent(); };
            _attachTimer.Start();

            FormClosing += OnFormClosing;
            Load += OnLoaded;
            Microsoft.Win32.SystemEvents.PowerModeChanged += OnPowerModeChanged;
        }

        private void OnDragEnter(object sender, DragEventArgs e)
        {
            if (e.Data.GetDataPresent(DataFormats.FileDrop))
                e.Effect = DragDropEffects.Copy;
            else
                e.Effect = DragDropEffects.None;
        }

        private void OnDragDrop(object sender, DragEventArgs e)
        {
            try
            {
                string[] files = (string[])e.Data.GetData(DataFormats.FileDrop);
                if (files != null && files.Length > 0)
                {
                    ApplyFile(files[0]);
                }
            }
            catch (Exception ex)
            {
                MessageBox.Show(this, "Could not load file: " + ex.Message, "Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void ApplyFile(string filePath)
        {
            if (!File.Exists(filePath))
            {
                MessageBox.Show(this, "File not found: " + filePath, "File Error", MessageBoxButtons.OK, MessageBoxIcon.Error);
                return;
            }

            string ext = Path.GetExtension(filePath).ToLowerInvariant();
            string[] videoExts = { ".mp4", ".wmv", ".avi", ".m4v", ".mkv", ".mov", ".webm" };
            string[] imageExts = { ".png", ".jpg", ".jpeg", ".bmp", ".gif" };

            string type;
            if (videoExts.Contains(ext))
                type = "video";
            else if (imageExts.Contains(ext))
                type = "image";
            else
            {
                MessageBox.Show(this, "Unsupported format (" + ext + "). Please choose an image (PNG, JPG, GIF, BMP) or video (MP4, MKV, WebM, AVI).",
                    "Unsupported File", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return;
            }

            _settings.Type = type;
            _settings.Source = filePath;
            SaveSettings();
            UpdatePreview();
            StartWallpaper();
        }

        private void UpdatePreview()
        {
            if (InvokeRequired)
            {
                BeginInvoke((MethodInvoker)UpdatePreview);
                return;
            }

            if (String.IsNullOrEmpty(_settings.Source) || !File.Exists(_settings.Source))
            {
                _currentFileLabel.Text = "No wallpaper selected yet.";
                if (_previewBox.Image != null)
                {
                    var old = _previewBox.Image;
                    _previewBox.Image = null;
                    old.Dispose();
                }
                return;
            }

            _currentFileLabel.Text = Path.GetFileName(_settings.Source);
            if (String.Equals(_settings.Type, "image", StringComparison.OrdinalIgnoreCase))
            {
                try
                {
                    using (var fs = new FileStream(_settings.Source, FileMode.Open, FileAccess.Read))
                    using (var ms = new MemoryStream())
                    {
                        fs.CopyTo(ms);
                        ms.Position = 0;
                        var old = _previewBox.Image;
                        _previewBox.Image = Image.FromStream(ms);
                        if (old != null) old.Dispose();
                    }
                }
                catch
                {
                    _previewBox.Image = null;
                }
            }
            else
            {
                if (_previewBox.Image != null)
                {
                    var old = _previewBox.Image;
                    _previewBox.Image = null;
                    old.Dispose();
                }
                _currentFileLabel.Text = "🎬 " + Path.GetFileName(_settings.Source);
            }
        }

        private void OnLoaded(object sender, EventArgs e)
        {
            try
            {
                SetStartup(_settings.StartWithWindows);
            }
            catch { }

            UpdatePreview();

            bool isLocalWallpaper = String.Equals(_settings.Type, "video", StringComparison.OrdinalIgnoreCase) ||
                String.Equals(_settings.Type, "image", StringComparison.OrdinalIgnoreCase);
            bool hasWallpaper = isLocalWallpaper && !String.IsNullOrEmpty(_settings.Source) && File.Exists(_settings.Source);
            if (hasWallpaper)
            {
                try
                {
                    _surface.Apply(_settings.Type, _settings.Source);
                }
                catch (Exception exception)
                {
                    SetStatus("Couldn't start wallpaper: " + exception.Message);
                    if (_backgroundLaunch)
                        ShowWindow();
                }
            }
            else
            {
                if (String.Equals(_settings.Type, "web", StringComparison.OrdinalIgnoreCase))
                    SetStatus("Webpage wallpapers aren't supported. Choose a video or image instead.");
                else if (!String.IsNullOrEmpty(_settings.Source))
                    SetStatus("The saved wallpaper file is unavailable. Choose it again.");
                else
                    SetStatus("Choose an image, GIF, or video to start.");

                if (_backgroundLaunch)
                    ShowWindow();
                return;
            }

            if (_backgroundLaunch)
                BeginInvoke((MethodInvoker)delegate { Hide(); });
        }

        private void ChooseWallpaper(string type)
        {
            using (var dialog = new OpenFileDialog())
            {
                dialog.Title = type == "video" ? "Choose a video wallpaper" : "Choose an image or animated GIF";
                dialog.CheckFileExists = true;
                dialog.Multiselect = false;
                dialog.Filter = type == "video"
                    ? "Video files (*.mp4;*.wmv;*.avi;*.m4v;*.mkv;*.mov;*.webm)|*.mp4;*.wmv;*.avi;*.m4v;*.mkv;*.mov;*.webm|All files (*.*)|*.*"
                    : "Image files (*.png;*.jpg;*.jpeg;*.bmp;*.gif)|*.png;*.jpg;*.jpeg;*.bmp;*.gif|All files (*.*)|*.*";

                if (dialog.ShowDialog(this) == DialogResult.OK)
                {
                    ApplyFile(dialog.FileName);
                }
            }
        }

        private void StartWallpaper()
        {
            try
            {
                _paused = false;
                _pauseMenuItem.Text = "Pause wallpaper";
                _surface.Apply(_settings.Type, _settings.Source);
            }
            catch (Exception exception)
            {
                SetStatus("Couldn't start wallpaper.");
                MessageBox.Show(this, exception.Message, "Wallpaper could not be started",
                    MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void StartWithWindowsChanged(object sender, EventArgs e)
        {
            _settings.StartWithWindows = _startWithWindows.Checked;
            SaveSettings();
            try
            {
                SetStartup(_startWithWindows.Checked);
            }
            catch (Exception exception)
            {
                _startWithWindows.CheckedChanged -= StartWithWindowsChanged;
                _startWithWindows.Checked = !_settings.StartWithWindows;
                _startWithWindows.CheckedChanged += StartWithWindowsChanged;
                _settings.StartWithWindows = _startWithWindows.Checked;
                SaveSettings();
                MessageBox.Show(this, exception.Message, "Unable to update startup setting",
                    MessageBoxButtons.OK, MessageBoxIcon.Error);
            }
        }

        private void TogglePause()
        {
            _paused = !_paused;
            _surface.SetPaused(_paused);
            _pauseMenuItem.Text = _paused ? "Resume wallpaper" : "Pause wallpaper";
            SetStatus(_paused ? "Wallpaper paused." : "Wallpaper is running.");
        }

        private void OnPowerModeChanged(object sender, Microsoft.Win32.PowerModeChangedEventArgs e)
        {
            if (e.Mode == Microsoft.Win32.PowerModes.Resume)
                BeginInvoke((MethodInvoker)delegate { _surface.RefreshDesktopParent(); });
        }

        protected override void WndProc(ref Message m)
        {
            if (m.Msg == (int)Program.WM_SHOWME)
            {
                ShowWindow();
            }
            base.WndProc(ref m);
        }

        private void ShowWindow()
        {
            Show();
            WindowState = FormWindowState.Normal;
            BringToFront();
            Activate();
        }

        private void SetStatus(string text)
        {
            if (IsDisposed)
                return;
            if (InvokeRequired)
            {
                BeginInvoke((MethodInvoker)delegate { SetStatus(text); });
                return;
            }

            _status.Text = text;
            if (text.StartsWith("Couldn't", StringComparison.OrdinalIgnoreCase) ||
                text.StartsWith("Could not", StringComparison.OrdinalIgnoreCase))
                _trayIcon.ShowBalloonTip(5000, "Live Wallpaper", text, ToolTipIcon.Error);
        }

        private void OnFormClosing(object sender, FormClosingEventArgs e)
        {
            if (!_allowClose && e.CloseReason == CloseReason.UserClosing)
            {
                e.Cancel = true;
                Hide();
                return;
            }

            Microsoft.Win32.SystemEvents.PowerModeChanged -= OnPowerModeChanged;
            _attachTimer.Stop();
            _trayIcon.Visible = false;
            _surface.Dispose();
        }

        private void ExitApplication()
        {
            _allowClose = true;
            Close();
            Application.Exit();
        }

        private WallpaperSettings LoadSettings()
        {
            if (!File.Exists(_settingsPath))
                return new WallpaperSettings();

            try
            {
                using (var stream = File.OpenRead(_settingsPath))
                    return (WallpaperSettings)new XmlSerializer(typeof(WallpaperSettings)).Deserialize(stream);
            }
            catch (InvalidOperationException exception)
            {
                MessageBox.Show("Saved settings could not be read: " + exception.Message,
                    "Live Wallpaper settings", MessageBoxButtons.OK, MessageBoxIcon.Warning);
                return new WallpaperSettings();
            }
        }

        private void SaveSettings()
        {
            using (var stream = File.Create(_settingsPath))
                new XmlSerializer(typeof(WallpaperSettings)).Serialize(stream, _settings);
        }

        private static void SetStartup(bool enabled)
        {
            const string runKey = @"Software\Microsoft\Windows\CurrentVersion\Run";
            using (var key = Registry.CurrentUser.OpenSubKey(runKey, true))
            {
                if (key == null)
                    throw new InvalidOperationException("The Windows startup registry key is unavailable.");

                if (enabled)
                    key.SetValue("LiveWallpaper", "\"" + Application.ExecutablePath + "\" --background");
                else
                    key.DeleteValue("LiveWallpaper", false);
            }
        }
    }

    internal sealed class WallpaperSurface : IDisposable
    {
        [StructLayout(LayoutKind.Sequential)]
        private struct RECT
        {
            public int Left;
            public int Top;
            public int Right;
            public int Bottom;
        }

        private const uint SmtoNormal = 0;
        private const int GwlStyle = -16;
        private const int GwlExStyle = -20;
        private const int WsChild = 0x40000000;
        private const int WsPopup = unchecked((int)0x80000000);
        private const int WsVisible = 0x10000000;
        private const int WsExAppWindow = 0x00040000;
        private const int WsExToolWindow = 0x00000080;
        private const uint SwpNoZOrder = 0x0004;
        private const uint SwpNoActivate = 0x0010;
        private const uint SwpFrameChanged = 0x0020;
        private const uint SwpShowWindow = 0x0040;

        private WallpaperHostWindow _window;
        private WindowsMediaPlayerControl _video;
        private IntPtr _desktopParent;
        private bool _paused;

        public event Action<string> StatusChanged;

        public void Apply(string type, string source)
        {
            StopWallpaper();
            if (!File.Exists(source))
                throw new FileNotFoundException("The selected wallpaper file no longer exists.", source);

            bool isVideo = String.Equals(type, "video", StringComparison.OrdinalIgnoreCase);
            if (!isVideo && !String.Equals(type, "image", StringComparison.OrdinalIgnoreCase))
                throw new NotSupportedException("Choose a local video, image, or animated GIF.");

            Rectangle bounds = SystemInformation.VirtualScreen;
            var window = new WallpaperHostWindow
            {
                BackColor = Color.Black,
                FormBorderStyle = FormBorderStyle.None,
                ShowInTaskbar = false,
                StartPosition = FormStartPosition.Manual,
                Location = new Point(-32000, -32000),
                Size = new Size(bounds.Width, bounds.Height)
            };

            if (isVideo)
            {
                _video = new WindowsMediaPlayerControl { Dock = DockStyle.Fill };
                window.Controls.Add(_video);
            }
            else
            {
                var picture = new PictureBox
                {
                    Image = Image.FromFile(source),
                    BackColor = Color.Black,
                    Dock = DockStyle.Fill,
                    SizeMode = PictureBoxSizeMode.Zoom
                };
                window.Controls.Add(picture);
            }

            _window = window;
            try
            {
                window.Show();
                AttachToDesktop();
                if (_video != null)
                    _video.Play(source);
                RaiseStatus("Wallpaper is running.");
            }
            catch
            {
                StopWallpaper();
                throw;
            }
        }

        public void RefreshDesktopParent()
        {
            if (_window == null || !_window.IsHandleCreated || !IsWindow(_window.Handle))
                return;

            IntPtr currentParent = GetParent(_window.Handle);
            IntPtr targetParent = DesktopWindow.FindWallpaperWorker();
            if (targetParent != IntPtr.Zero && currentParent != targetParent)
            {
                TryAttachToDesktop();
            }
        }

        public void SetPaused(bool paused)
        {
            _paused = paused;
            if (_video != null)
                _video.SetPaused(paused);
            if (_window != null && _window.IsHandleCreated)
                ShowWindow(_window.Handle, paused ? 0 : 8);
        }

        private void AttachToDesktop()
        {
            IntPtr parent = DesktopWindow.FindWallpaperWorker();
            if (parent == IntPtr.Zero)
                throw new Win32Exception("Could not find the Windows desktop surface.");

            IntPtr handle = _window.Handle;
            ClearLastError(0);
            IntPtr previousParent = SetParent(handle, parent);
            int parentError = Marshal.GetLastWin32Error();
            if (previousParent == IntPtr.Zero && parentError != 0)
                throw new Win32Exception(parentError, "Windows could not attach the wallpaper to the desktop.");

            int style = GetWindowLong(handle, GwlStyle);
            SetWindowLongChecked(handle, GwlStyle, (style & ~WsPopup) | WsChild | WsVisible);
            int exStyle = GetWindowLong(handle, GwlExStyle);
            SetWindowLongChecked(handle, GwlExStyle, (exStyle & ~WsExAppWindow) | WsExToolWindow);

            Rectangle bounds = SystemInformation.VirtualScreen;
            if (!SetWindowPos(handle, IntPtr.Zero, bounds.X, bounds.Y, bounds.Width, bounds.Height,
                SwpNoZOrder | SwpNoActivate | SwpFrameChanged | SwpShowWindow))
                throw new Win32Exception(Marshal.GetLastWin32Error(), "Windows could not size the wallpaper window.");

            _desktopParent = parent;
            ShowWindow(handle, _paused ? 0 : 8);
        }

        private static void SetWindowLongChecked(IntPtr window, int index, int value)
        {
            ClearLastError(0);
            int previous = SetWindowLong(window, index, value);
            int error = Marshal.GetLastWin32Error();
            if (previous == 0 && error != 0)
                throw new Win32Exception(error, "Windows could not update the wallpaper window style.");
        }

        private void TryAttachToDesktop()
        {
            try
            {
                AttachToDesktop();
            }
            catch (Win32Exception exception)
            {
                StopWallpaper();
                RaiseStatus("Could not attach wallpaper to the desktop: " + exception.Message);
            }
        }

        private void StopWallpaper()
        {
            if (_video != null)
            {
                _video.Stop();
                _video = null;
            }

            if (_window != null)
            {
                _window.Close();
                _window.Dispose();
                _window = null;
            }

            _desktopParent = IntPtr.Zero;
        }

        private void RaiseStatus(string message)
        {
            Action<string> handler = StatusChanged;
            if (handler != null)
                handler(message);
        }

        public void Dispose()
        {
            StopWallpaper();
        }

        private sealed class DesktopWindow
        {
            public static IntPtr FindWallpaperWorker()
            {
                IntPtr progman = FindWindow("Progman", null);
                if (progman != IntPtr.Zero)
                {
                    IntPtr result;
                    SendMessageTimeout(progman, 0x052C, new IntPtr(0xD), new IntPtr(1),
                        SmtoNormal, 1000, out result);
                    SendMessageTimeout(progman, 0x052C, IntPtr.Zero, IntPtr.Zero,
                        SmtoNormal, 1000, out result);
                }

                IntPtr workerW = IntPtr.Zero;

                EnumWindows(delegate (IntPtr hwnd, IntPtr lParam)
                {
                    IntPtr shellView = FindWindowEx(hwnd, IntPtr.Zero, "SHELLDLL_DefView", null);
                    if (shellView != IntPtr.Zero)
                    {
                        workerW = FindWindowEx(IntPtr.Zero, hwnd, "WorkerW", null);
                    }
                    return true;
                }, IntPtr.Zero);

                if (workerW != IntPtr.Zero)
                    return workerW;

                if (progman != IntPtr.Zero)
                {
                    workerW = FindWindowEx(IntPtr.Zero, progman, "WorkerW", null);
                    if (workerW != IntPtr.Zero)
                        return workerW;
                }

                return progman != IntPtr.Zero ? progman : IntPtr.Zero;
            }
        }

        private delegate bool EnumWindowsProc(IntPtr window, IntPtr state);

        [DllImport("user32.dll")]
        private static extern IntPtr GetParent(IntPtr hWnd);
        [DllImport("user32.dll", CharSet = CharSet.Auto)]
        private static extern IntPtr FindWindow(string className, string windowName);
        [DllImport("user32.dll", CharSet = CharSet.Auto)]
        private static extern IntPtr FindWindowEx(IntPtr parent, IntPtr childAfter, string className, string windowName);
        [DllImport("user32.dll")]
        private static extern bool EnumWindows(EnumWindowsProc callback, IntPtr state);
        [DllImport("user32.dll")]
        private static extern bool GetWindowRect(IntPtr window, out RECT rect);
        [DllImport("user32.dll", SetLastError = true)]
        private static extern IntPtr SetParent(IntPtr child, IntPtr newParent);
        [DllImport("kernel32.dll", EntryPoint = "SetLastError", SetLastError = true)]
        private static extern void ClearLastError(uint errorCode);
        [DllImport("user32.dll", EntryPoint = "GetWindowLong", SetLastError = true)]
        private static extern int GetWindowLong(IntPtr window, int index);
        [DllImport("user32.dll", EntryPoint = "SetWindowLong", SetLastError = true)]
        private static extern int SetWindowLong(IntPtr window, int index, int value);
        [DllImport("user32.dll", SetLastError = true)]
        private static extern bool SetWindowPos(IntPtr window, IntPtr insertAfter, int x, int y,
            int width, int height, uint flags);
        [DllImport("user32.dll")]
        private static extern bool ShowWindow(IntPtr window, int command);
        [DllImport("user32.dll")]
        private static extern bool IsWindow(IntPtr window);
        [DllImport("user32.dll", SetLastError = true)]
        private static extern IntPtr SendMessageTimeout(IntPtr window, uint message, IntPtr wParam,
            IntPtr lParam, uint flags, uint timeout, out IntPtr result);
    }

    internal sealed class WallpaperHostWindow : Form
    {
        protected override bool ShowWithoutActivation
        {
            get { return true; }
        }
    }

    internal sealed class WindowsMediaPlayerControl : AxHost
    {
        private const string PlayerClsid = "6BF52A52-394A-11D3-B153-00C04F79FAA6";
        private object _player;

        public WindowsMediaPlayerControl() : base(PlayerClsid)
        {
            BackColor = Color.Black;
        }

        public void Play(string path)
        {
            try
            {
                _player = GetOcx();
                if (_player == null)
                    throw new InvalidOperationException("Windows Media Player ActiveX component could not be loaded.");

                object settings = GetComProperty(_player, "settings");
                SetComProperty(settings, "autoStart", true);
                SetComProperty(settings, "mute", true);
                SetComProperty(settings, "volume", 0);
                InvokeComMethod(settings, "setMode", "loop", true);

                SetComProperty(_player, "uiMode", "none");
                SetComProperty(_player, "stretchToFit", true);
                SetComProperty(_player, "enableContextMenu", false);
                SetComProperty(_player, "URL", path);
                InvokeComMethod(GetComProperty(_player, "controls"), "play");
            }
            catch (Exception ex)
            {
                throw new InvalidOperationException("Video error: " + ex.Message, ex);
            }
        }

        public void SetPaused(bool paused)
        {
            if (_player == null)
                return;
            object controls = GetComProperty(_player, "controls");
            InvokeComMethod(controls, paused ? "pause" : "play");
        }

        public void Stop()
        {
            if (_player == null)
                return;
            try
            {
                InvokeComMethod(GetComProperty(_player, "controls"), "stop");
            }
            catch (COMException) { }
            _player = null;
        }

        private static object GetComProperty(object target, string name)
        {
            return target.GetType().InvokeMember(name, BindingFlags.GetProperty, null, target, null);
        }

        private static void SetComProperty(object target, string name, object value)
        {
            target.GetType().InvokeMember(name, BindingFlags.SetProperty, null, target, new[] { value });
        }

        private static void InvokeComMethod(object target, string name, params object[] arguments)
        {
            target.GetType().InvokeMember(name, BindingFlags.InvokeMethod, null, target, arguments);
        }
    }
}
