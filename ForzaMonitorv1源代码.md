### App.xaml

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\App.xaml`

```
<Application x:Class="ForzaMonitor.App"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             StartupUri="MainWindow.xaml">
    <Application.Resources>
        <ResourceDictionary>
            <ResourceDictionary.MergedDictionaries>
                <ResourceDictionary Source="Themes/DarkTheme.xaml"/>
            </ResourceDictionary.MergedDictionaries>
        </ResourceDictionary>
    </Application.Resources>
</Application>
```

---

### App.xaml.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\App.xaml.cs`

```
using System.Windows;

namespace ForzaMonitor
{
    public partial class App : Application
    {
        protected override void OnStartup(StartupEventArgs e)
        {
            base.OnStartup(e);
            System.Text.Encoding.RegisterProvider(System.Text.CodePagesEncodingProvider.Instance);
        }
    }
}
```

---

### AssemblyInfo.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\AssemblyInfo.cs`

```
using System.Windows;

[assembly: ThemeInfo(
    ResourceDictionaryLocation.None,            //where theme specific resource dictionaries are located
                                                //(used if a resource is not found in the page,
                                                // or application resource dictionaries)
    ResourceDictionaryLocation.SourceAssembly   //where the generic resource dictionary is located
                                                //(used if a resource is not found in the page,
                                                // app, or any theme specific resource dictionaries)
)]

```

---

### ForzaMonitor.csproj

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\ForzaMonitor.csproj`

```
<Project Sdk="Microsoft.NET.Sdk">

	<PropertyGroup>
		<OutputType>WinExe</OutputType>
		<TargetFramework>net8.0-windows</TargetFramework>
		<Nullable>enable</Nullable>
		<ImplicitUsings>enable</ImplicitUsings>
		<UseWPF>true</UseWPF>
		<ApplicationIcon />
		<AssemblyName>ForzaMonitor</AssemblyName>
		<RootNamespace>ForzaMonitor</RootNamespace>
		

	</PropertyGroup>

	<ItemGroup>
		<PackageReference Include="SkiaSharp" Version="2.88.9" />
		<PackageReference Include="SkiaSharp.Views.WPF" Version="2.88.9" />
		<PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
	</ItemGroup>

	<ProjectExtensions><VisualStudio><UserProperties /></VisualStudio></ProjectExtensions>

</Project>
```

---

### MainWindow.xaml

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\MainWindow.xaml`

```
<Window x:Class="ForzaMonitor.MainWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        xmlns:controls="clr-namespace:ForzaMonitor.Controls"
        Title="Forza Monitor - 极限竞速遥测监控" 
        Width="1500" Height="920"
        MinWidth="960" MinHeight="600"
        WindowStartupLocation="CenterScreen"
        Background="{StaticResource PrimaryBackgroundBrush}"
        FontFamily="Microsoft YaHei UI, Segoe UI"
        Closing="Window_Closing"
        KeyDown="Window_KeyDown">

    <Grid>
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <!-- Top Bar -->
        <Border Grid.Row="0" Background="{StaticResource SecondaryBackgroundBrush}"
                BorderBrush="{StaticResource BorderBrush}" BorderThickness="0,0,0,1">
            <Grid>
                <Grid.RowDefinitions>
                    <RowDefinition Height="Auto"/>
                    <RowDefinition Height="Auto"/>
                </Grid.RowDefinitions>

                <Border Grid.Row="0" Padding="8,5">
                    <DockPanel>
                        <StackPanel DockPanel.Dock="Right" Orientation="Horizontal" VerticalAlignment="Center">
                            <!-- 已将右上角状态移至第二栏 -->
                        </StackPanel>

                        <StackPanel Orientation="Horizontal" VerticalAlignment="Center">
                            <TextBlock Text="监听: " VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}"/>
                            <TextBox x:Name="TxtAddress" Text="127.0.0.1" Width="100" Height="26" VerticalContentAlignment="Center"/>
                            <TextBlock Text=" : " VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}"/>
                            <TextBox x:Name="TxtPort" Text="8000" Width="50" Height="26" VerticalContentAlignment="Center"/>
                            <Separator Style="{x:Null}" Width="1" Background="{StaticResource BorderBrush}" Margin="8,2"/>
                            <!-- 修改后的工具栏片段 -->
                            <Button x:Name="BtnStart" Content="▶ 开始" Click="BtnStart_Click" Style="{StaticResource SuccessButton}"/>
                            <Button x:Name="BtnStop" Content="■ 停止" Click="BtnStop_Click" Style="{StaticResource DangerButton}" IsEnabled="False"/>


                            <Button Content="↺ 重置" Click="BtnReset_Click"/>
                            <Button Content="💾 保存" Click="BtnSave_Click"/>
                            <Button Content="📂 读取" Click="BtnLoad_Click"/>
                            <Separator Style="{x:Null}" Width="1" Background="{StaticResource BorderBrush}" Margin="8,2"/>

                            <Button Content="＋ 新建图表" Click="BtnNewChart_Click" Style="{StaticResource AccentButton}"/>
                            <Button Content="⊞ 合并" Click="BtnMergeCharts_Click" ToolTip="合并多个图表"/>
                            <Separator Style="{x:Null}" Width="1" Background="{StaticResource BorderBrush}" Margin="8,2"/>

                            <Button x:Name="BtnSimulator" Content="🎮 模拟器" Click="BtnSimulator_Click"/>
                            <Separator Style="{x:Null}" Width="1" Background="{StaticResource BorderBrush}" Margin="8,2"/>

                            <CheckBox x:Name="ChkShowLivePanel" Content="实时数据面板" IsChecked="True" Click="ToggleLivePanel"
                                      VerticalAlignment="Center" Foreground="{StaticResource PrimaryTextBrush}" FontSize="12"/>
                        </StackPanel>
                    </DockPanel>
                </Border>

                <!-- 第二栏：图表设置、状态统计、快捷键 -->
                <Border Grid.Row="1" Padding="8,3" Background="{StaticResource PrimaryBackgroundBrush}">
                    <DockPanel>             
                    
                        <!-- 右侧对齐区域 -->
                        <StackPanel DockPanel.Dock="Right" Orientation="Horizontal" VerticalAlignment="Center">

                        
                        <!-- 删除所有图表按钮 -->
                        <Button Content="✕ 删除所有图表" Click="BtnDeleteAllCharts_Click" 
                                ToolTip="一键清除当前窗口中的所有图表" 
                                Margin="0,0,10,0" Padding="8,2" FontSize="11"
                                Style="{StaticResource DangerButton}"/>

                        <!-- 显示并设置快捷键的按钮 -->
                        <Button x:Name="BtnSetShortcut" Content="监听快捷键: F8" Click="BtnSetShortcut_Click" 
                                ToolTip="点击后按下任意键即可更改监听快捷键" MinWidth="80" 
                                Margin="0,0,4,0" Padding="8,2" FontSize="11"/>

                        <!-- 快捷键提示按钮 -->
                        <Button Content="⌨ 快捷键列表" Click="BtnShortcuts_Click" DockPanel.Dock="Right" 
                                VerticalAlignment="Center" HorizontalAlignment="Right" Padding="8,2" FontSize="11" 
                                Style="{StaticResource AccentButton}"/>

                        </StackPanel>
                        
                        <!-- 左侧对齐区域 -->
                        <StackPanel Orientation="Horizontal">
                            <TextBlock Text="采样速率: " VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}" FontSize="12"/>
                            <TextBox x:Name="TxtSampleHz" Text="100" Width="42" Height="24" VerticalContentAlignment="Center" FontSize="12"/>
                            <TextBlock Text=" Hz   " VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}" FontSize="12"/>
                            
                            <TextBlock Text="刷新频率: " VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}" FontSize="12"/>
                            <TextBox x:Name="TxtRefreshFps" Text="100" Width="42" Height="24" VerticalContentAlignment="Center" FontSize="12"/>
                            <TextBlock Text=" FPS   " VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}" FontSize="12"/>
                            
                            <TextBlock Text="最大记录: " VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}" FontSize="12"/>
                            <TextBox x:Name="TxtMaxDuration" Text="600" Width="48" Height="24" VerticalContentAlignment="Center" FontSize="12"/>
                            <TextBlock Text=" 秒   " VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}" FontSize="12"/>
                            

                            <!-- 移过来的状态指示器 -->
                            <TextBlock Text="有效采样: " Foreground="{StaticResource SecondaryTextBrush}" VerticalAlignment="Center" FontSize="12"/>
                            <TextBlock x:Name="TxtPhysicsHz" Text="0" Foreground="{StaticResource SuccessBrush}" Width="35" TextAlignment="Right" FontWeight="SemiBold" VerticalAlignment="Center"/>
                            <TextBlock Text=" Hz   " Foreground="{StaticResource SuccessBrush}" FontSize="11" VerticalAlignment="Bottom" Margin="2,0,0,3"/>

                            <TextBlock Text="网络总计: " Foreground="{StaticResource SecondaryTextBrush}" VerticalAlignment="Center" FontSize="12"/>
                            <TextBlock x:Name="TxtNetworkHz" Text="0" Foreground="{StaticResource WarningBrush}" Width="35" TextAlignment="Right" FontWeight="SemiBold" VerticalAlignment="Center"/>
                            <TextBlock Text=" Hz   " Foreground="{StaticResource WarningBrush}" FontSize="11" VerticalAlignment="Bottom" Margin="2,0,0,3"/>

                            <TextBlock Text="界面刷新: " Foreground="{StaticResource SecondaryTextBrush}" VerticalAlignment="Center" FontSize="12"/>
                            <TextBlock x:Name="TxtFps" Text="0 FPS   " Foreground="{StaticResource SuccessBrush}" Width="55" FontWeight="SemiBold" VerticalAlignment="Center"/>

                            <TextBlock Text="数据记录: " Foreground="{StaticResource SecondaryTextBrush}" VerticalAlignment="Center" FontSize="12"/>
                            <TextBlock x:Name="TxtDataCount" Text="0" Foreground="{StaticResource AccentBrush}" Width="80" FontWeight="SemiBold" VerticalAlignment="Center"/>
                        </StackPanel>
                    </DockPanel>
                </Border>
            </Grid>
        </Border>

        <!-- Main Content -->
        <Grid Grid.Row="1">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="*"/>
                <ColumnDefinition x:Name="LivePanelColumn" Width="Auto"/>
            </Grid.ColumnDefinitions>

            <Grid Grid.Column="0">
                <controls:EmptyStatePanel x:Name="EmptyState" Visibility="Visible"/>
                <controls:NoScrollWheelScrollViewer x:Name="ChartScrollViewer"
                    VerticalScrollBarVisibility="Auto" HorizontalScrollBarVisibility="Disabled"
                    Background="{StaticResource PrimaryBackgroundBrush}" Focusable="False"
                    Visibility="Collapsed">
                    <StackPanel x:Name="ChartContainer" Orientation="Vertical"/>
                </controls:NoScrollWheelScrollViewer>
            </Grid>
            <controls:LiveDataPanel x:Name="LivePanel" Grid.Column="1" Width="220"/>
        </Grid>

        <!-- Global Sync Controls -->
        <Border Grid.Row="2" Background="{StaticResource TertiaryBackgroundBrush}" BorderBrush="{StaticResource BorderBrush}" BorderThickness="0,1,0,0" Padding="12,6">
            <Grid>
                <Grid.ColumnDefinitions>
                    <ColumnDefinition Width="Auto"/>
                    <ColumnDefinition Width="*"/>
                    <ColumnDefinition Width="Auto"/>
                </Grid.ColumnDefinitions>
                
                <StackPanel Orientation="Horizontal" VerticalAlignment="Center">
                    <TextBlock Text="全局缩放:" FontWeight="Bold" Foreground="{StaticResource AccentBrush}" VerticalAlignment="Center" Margin="0,0,10,0"/>
                    <Button Content="X 放大" Click="GlobalZoomXIn_Click" Padding="8,2" FontSize="11"/>
                    <Button Content="X 缩小" Click="GlobalZoomXOut_Click" Padding="8,2" FontSize="11"/>
                    <Separator Style="{x:Null}" Width="10"/>
                    <Button Content="Y 放大" Click="GlobalZoomYIn_Click" Padding="8,2" FontSize="11"/>
                    <Button Content="Y 缩小" Click="GlobalZoomYOut_Click" Padding="8,2" FontSize="11"/>
                    <Separator Style="{x:Null}" Width="10"/>
                    <Button Content="重置视图" Click="GlobalReset_Click" Padding="8,2" FontSize="11"/>
                </StackPanel>

                <Grid Grid.Column="1" Margin="20,0">
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="Auto"/>
                        <ColumnDefinition Width="*"/>
                        <ColumnDefinition Width="Auto"/>
                    </Grid.ColumnDefinitions>
                    <TextBlock Grid.Column="0" Text="时间轴:" VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}" FontSize="12" Margin="0,0,8,0"/>
                    <Slider x:Name="GlobalXSlider" Grid.Column="1" Minimum="0" Maximum="100" Value="0" 
                            VerticalAlignment="Center" 
                            Thumb.DragStarted="GlobalXSlider_DragStarted" 
                            Thumb.DragCompleted="GlobalXSlider_DragCompleted" 
                            ValueChanged="GlobalXSlider_ValueChanged"/>
                    <TextBlock x:Name="TxtGlobalTime" Grid.Column="2" Text="0.0s" Width="80" TextAlignment="Left" VerticalAlignment="Center" Foreground="{StaticResource PrimaryTextBrush}" FontSize="12" Margin="1,0,0,0"/>
                </Grid>


                <!-- 全局控制栏的右侧部分 -->
                <StackPanel Grid.Column="2" Orientation="Horizontal" VerticalAlignment="Center" HorizontalAlignment="Right">
    
                    <!-- 新增：全部连线功能 -->
                    <TextBlock Text="全部连线:" VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}" Margin="0,0,5,0" FontSize="12"/>
                    <CheckBox x:Name="ChkGlobalConnect" IsChecked="False" VerticalAlignment="Center"
                              Click="GlobalConnect_Changed"/>

                    <!-- 修改：文字在左，复选框在右 -->
                    <TextBlock Text="  全部跟随:" VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}" Margin="0,0,5,0" FontSize="12"/>
                    <CheckBox x:Name="ChkGlobalAutoScroll" IsChecked="True" VerticalAlignment="Center"
                              Checked="GlobalAutoScroll_Changed" Unchecked="GlobalAutoScroll_Changed"/>
                </StackPanel>
            </Grid>
        </Border>

        <!-- Status Bar -->
        <Border Grid.Row="3" Background="{StaticResource SecondaryBackgroundBrush}"
                BorderBrush="{StaticResource BorderBrush}" BorderThickness="0,1,0,0" Padding="10,4">
            <DockPanel>
                <TextBlock DockPanel.Dock="Right" x:Name="TxtConnectionStatus" Text="● 未连接"
                           Foreground="{StaticResource DangerBrush}" VerticalAlignment="Center" FontSize="13"/>
                <TextBlock x:Name="TxtStatus" Text="就绪"
                           Foreground="{StaticResource SecondaryTextBrush}" VerticalAlignment="Center" FontSize="13"/>
            </DockPanel>
        </Border>
    </Grid>
</Window>
```

---

### MainWindow.xaml.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\MainWindow.xaml.cs`

```
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;
using System.Windows.Threading;
using Microsoft.Win32;
using ForzaMonitor.Controls;
using ForzaMonitor.Models;
using ForzaMonitor.Services;

namespace ForzaMonitor
{
    public partial class MainWindow : Window
    {
        private readonly TelemetryDataStore _dataStore;
        private readonly UdpTelemetryService _udpService;
        private readonly CrosshairSyncService _crosshairService;
        private readonly SimulatorService _simulator;
        private readonly List<ChartHostPanel> _chartHosts = new();
        private readonly List<ChartConfiguration> _chartConfigs = new();
        private readonly List<Window> _detachedWindows = new();
        private readonly List<ChartPanel> _detachedPanels = new();
        private DispatcherTimer? _renderTimer;
        private bool _isGlobalSliderDragging = false;
        private bool _isInternalViewUpdate = false;
        private int _targetFps = 100;

        private int _uiFrameCount = 0;
        private DateTime _lastUiFpsTime = DateTime.UtcNow;
        private bool _dataReceivedOnce = false;

        private Key _toggleListenKey = Key.F8; // 定义快捷键，方便以后做设置界面修改
        private DateTime _lastStartTime = DateTime.MinValue; // 记录开始时间用于防误触
        private bool _isCapturingKey = false;
        private double _currentGlobalTimeSec = 0;   // 当前全局时间（秒，相对基准时间戳）

        public MainWindow()
        {
            InitializeComponent();

            _dataStore = new TelemetryDataStore(600, 100);
            _crosshairService = new CrosshairSyncService();
            _udpService = new UdpTelemetryService(_dataStore);
            _simulator = new SimulatorService();

            LivePanel.Initialize(_dataStore);

            _udpService.OnStarted += () => Dispatcher.Invoke(() => {
                BtnStart.IsEnabled = false; BtnStop.IsEnabled = true;
                TxtAddress.IsEnabled = false; TxtPort.IsEnabled = false;
                TxtConnectionStatus.Text = "● 监听中";
                TxtConnectionStatus.Foreground = FindResource("WarningBrush") as SolidColorBrush;
            });
            _udpService.OnStopped += () => Dispatcher.Invoke(() => {
                BtnStart.IsEnabled = true; BtnStop.IsEnabled = false;
                TxtAddress.IsEnabled = true; TxtPort.IsEnabled = true;
                TxtConnectionStatus.Text = _dataReceivedOnce ? "● 已断开" : "● 已停止";
                TxtConnectionStatus.Foreground = FindResource("DangerBrush") as SolidColorBrush;
            });
            _udpService.OnDataReceived += _ => {
                if (!_dataReceivedOnce)
                {
                    _dataReceivedOnce = true;
                    Dispatcher.BeginInvoke(() => {
                        TxtConnectionStatus.Text = "● 已连接";
                        TxtConnectionStatus.Foreground = FindResource("SuccessBrush") as SolidColorBrush;
                    }, DispatcherPriority.Background);
                }
            };

            SetupRenderTimer();
            UpdateEmptyState();
        }

        private void SetupRenderTimer()
        {
            _renderTimer?.Stop();
            _renderTimer = new DispatcherTimer(DispatcherPriority.Send)
            {
                Interval = TimeSpan.FromMilliseconds(1000.0 / _targetFps)
            };

            _renderTimer.Tick += (s, e) => {
                TxtPhysicsHz.Text = _dataStore.PhysicsSampleRate.ToString("F0");
                TxtNetworkHz.Text = _dataStore.CurrentSampleRate.ToString("F0");
                TxtDataCount.Text = $"{_dataStore.Count:N0}";

                _uiFrameCount++;
                var now = DateTime.UtcNow;
                double elapsed = (now - _lastUiFpsTime).TotalSeconds;
                if (elapsed >= 1.0)
                {
                    TxtFps.Text = $"{(_uiFrameCount / elapsed):F0} FPS";
                    _uiFrameCount = 0;
                    _lastUiFpsTime = now;
                }

                foreach (var h in _chartHosts) h.ChartPanel.Refresh();
                // 把当前全局时间广播给所有支持高亮的图表
                PropagateGlobalTime();
                foreach (var p in _detachedPanels) p.Refresh();

                if (LivePanel.Visibility == Visibility.Visible)
                {
                    LivePanel.Update();
                }

                UpdateGlobalSliderUI();
            };
            _renderTimer.Start();
        }

        private void UpdateEmptyState()
        {
            bool has = _chartHosts.Count > 0;
            EmptyState.Visibility = has ? Visibility.Collapsed : Visibility.Visible;
            ChartScrollViewer.Visibility = has ? Visibility.Visible : Visibility.Collapsed;
        }

        private void ToggleLivePanel(object sender, RoutedEventArgs e)
        {
            if (LivePanel == null || LivePanelColumn == null) return;
            bool isVisible = ChkShowLivePanel.IsChecked == true;
            LivePanel.Visibility = isVisible ? Visibility.Visible : Visibility.Collapsed;
            LivePanelColumn.Width = isVisible ? GridLength.Auto : new GridLength(0);
        }

        // 修复快捷键列表窗口（增加 Padding 解决裁切，优化布局）
        private void BtnShortcuts_Click(object sender, RoutedEventArgs e)
        {
            var win = new Window
            {
                Title = "快捷键列表",
                Width = 320,
                Height = 300,
                WindowStartupLocation = WindowStartupLocation.CenterOwner,
                ResizeMode = ResizeMode.NoResize,
                Background = FindResource("PrimaryBackgroundBrush") as Brush,
                Owner = this
            };

            // 使用 Border 替代 Grid，因为 Border 支持 Padding 属性
            var mainContainer = new Border { Padding = new Thickness(20, 10, 20, 10) };

            var text = new TextBlock
            {
                Text = $"【全局操作】\n{_toggleListenKey} : 开始 / 停止监听 (防误触1秒)\n\n" +
                       "【图表操作】\n" +
                       "左键拖拽 : 水平平移视图\n" +
                       "Shift + 左键拖拽 : 垂直平移视图\n" +
                       "滚轮 : 缩放 X 轴\n" +
                       "Shift + 滚轮 : 缩放 Y 轴",
                Foreground = FindResource("PrimaryTextBrush") as Brush,
                FontSize = 13,
                LineHeight = 26,
                TextWrapping = TextWrapping.Wrap,
                VerticalAlignment = VerticalAlignment.Top
            };

            mainContainer.Child = text;
            win.Content = mainContainer;
            win.ShowDialog();
        }

        //删除所有图表
        private void BtnDeleteAllCharts_Click(object sender, RoutedEventArgs e)
        {
            // 检查是否有图表可删除
            if (_chartHosts.Count == 0 && _detachedWindows.Count == 0)
            {
                TxtStatus.Text = "当前没有图表可删除";
                return;
            }

            // 弹出确认对话框
            if (MessageBox.Show("您确定要删除所有图表吗？\n此操作不可撤销。", "确认删除",
                MessageBoxButton.YesNo, MessageBoxImage.Warning) != MessageBoxResult.Yes)
            {
                return;
            }

            // 1. 清理主窗口中的图表
            foreach (var host in _chartHosts.ToList())
            {
                host.ChartPanel.Cleanup();
            }
            _chartHosts.Clear();
            ChartContainer.Children.Clear();

            // 2. 关闭并清理所有独立窗口
            foreach (var win in _detachedWindows.ToList())
            {
                win.Close(); // 这会自动触发 Closed 事件，从而清理 _detachedPanels
            }
            _detachedWindows.Clear();

            // 3. 清理总配置列表
            _chartConfigs.Clear();

            // 4. 更新 UI 状态
            UpdateEmptyState();
            TxtStatus.Text = "所有图表已删除";
        }

        private void BtnNewChart_Click(object sender, RoutedEventArgs e)
        {
            var existingNames = _chartConfigs.Select(c => c.Title).ToList();
            var dlg = new NewChartDialog(existingNames) { Owner = this };

            if (dlg.ShowDialog() == true && dlg.ResultConfigs != null)
            {
                foreach (var config in dlg.ResultConfigs)
                {
                    if (dlg.OpenInNewWindow) OpenChartInNewWindow(config);
                    else AddChartToMainWindow(config);
                }
            }
            UpdateEmptyState();
        }

        private void AddChartToMainWindow(ChartConfiguration config)
        {
            _chartConfigs.Add(config);
            var panel = new ChartPanel();
            panel.Initialize(_dataStore, _crosshairService, config);

            panel.ChartControl.OnViewChanged += OnChartControlViewChanged;

            panel.OnRequestDelete += p => {
                var host = _chartHosts.FirstOrDefault(h => h.ChartPanel == p);
                if (host != null)
                {
                    ChartContainer.Children.Remove(host);
                    _chartHosts.Remove(host);
                    _chartConfigs.Remove(p.Configuration);
                }
                UpdateEmptyState();
            };

            panel.OnRequestDetach += p => {
                var host = _chartHosts.FirstOrDefault(h => h.ChartPanel == p);
                if (host != null)
                {
                    ChartContainer.Children.Remove(host);
                    _chartHosts.Remove(host);
                    _chartConfigs.Remove(p.Configuration);
                    OpenChartInNewWindow(p.Configuration);
                }
                UpdateEmptyState();
            };

            var host = new ChartHostPanel(panel);
            _chartHosts.Add(host);
            ChartContainer.Children.Add(host);
        }

        private void OpenChartInNewWindow(ChartConfiguration config)
        {
            _chartConfigs.Add(config);
            var panel = new ChartPanel();
            panel.Initialize(_dataStore, _crosshairService, config);

            _detachedPanels.Add(panel);

            string title = string.IsNullOrEmpty(config.Title) ? "独立图表" : config.Title;
            var win = new Window
            {
                Title = $"Forza Monitor — {title}",
                Content = panel,
                Width = 1050,
                Height = 440,
                Background = FindResource("PrimaryBackgroundBrush") as Brush,
                FontFamily = new FontFamily("Microsoft YaHei UI, Segoe UI")
            };

            panel.OnRequestDelete += p => win.Close();

            win.Closed += (s, e) => {
                panel.Cleanup();
                _detachedPanels.Remove(panel);
                _chartConfigs.Remove(config);
                _detachedWindows.Remove(win);
            };

            _detachedWindows.Add(win);
            win.Show();
        }

        private void OnChartControlViewChanged()
        {
            if (_isInternalViewUpdate || _isGlobalSliderDragging) return;
            UpdateGlobalSliderUI();
        }

        private void UpdateGlobalSliderUI()
        {
            if (_chartHosts.Count == 0) return;

            _isInternalViewUpdate = true;

            var baseConfig = _chartHosts[0].ChartPanel.Configuration;
            double latestTime = _dataStore.GetLatestTimeSec();

            GlobalXSlider.Maximum = Math.Max(0.1, latestTime);

            if (!_isGlobalSliderDragging)
            {
                GlobalXSlider.Value = baseConfig.ViewXMin;
                TxtGlobalTime.Text = $"{baseConfig.ViewXMin:F1} / {baseConfig.ViewXMax:F1}s";
            }

            if (ChkGlobalAutoScroll.IsChecked != baseConfig.AutoScrollX)
                ChkGlobalAutoScroll.IsChecked = baseConfig.AutoScrollX;

            _isInternalViewUpdate = false;
        }

        private void PropagateGlobalTime()
        {
            // 全局时间 = 当前鼠标悬停的十字准线时间（若有），否则取 slider 值
            double gTime = _crosshairService.IsActive
                ? (_crosshairService.CurrentTimeSec ?? _currentGlobalTimeSec)
                : _currentGlobalTimeSec;

            foreach (var h in _chartHosts)
                h.ChartPanel.ChartControl.SetGlobalTime(gTime);

            foreach (var p in _detachedPanels)
                p.ChartControl.SetGlobalTime(gTime);
        }

        private void GlobalXSlider_ValueChanged(object sender, RoutedPropertyChangedEventArgs<double> e)
        {
            if (!_isGlobalSliderDragging || _isInternalViewUpdate || _chartHosts.Count == 0) return;

            double newMin = GlobalXSlider.Value;
            foreach (var host in _chartHosts)
            {
                var cfg = host.ChartPanel.Configuration;
                double currentRange = cfg.ViewXMax - cfg.ViewXMin;
                host.ChartPanel.Configuration.AutoScrollX = false;
                host.ChartPanel.ChartControl.SetViewX(newMin, newMin + currentRange);
            }
            TxtGlobalTime.Text = $"{newMin:F1}s";
            _currentGlobalTimeSec = newMin;
            PropagateGlobalTime();
        }

        private void GlobalXSlider_DragStarted(object sender, System.Windows.Controls.Primitives.DragStartedEventArgs e)
        {
            _isGlobalSliderDragging = true;
            ChkGlobalAutoScroll.IsChecked = false;
        }

        private void GlobalXSlider_DragCompleted(object sender, System.Windows.Controls.Primitives.DragCompletedEventArgs e)
        {
            _isGlobalSliderDragging = false;
        }

        private void GlobalZoomXIn_Click(object sender, RoutedEventArgs e) { foreach (var h in _chartHosts) h.ChartPanel.ChartControl.ZoomX(0.8); }
        private void GlobalZoomXOut_Click(object sender, RoutedEventArgs e) { foreach (var h in _chartHosts) h.ChartPanel.ChartControl.ZoomX(1.25); }
        private void GlobalZoomYIn_Click(object sender, RoutedEventArgs e) { foreach (var h in _chartHosts) h.ChartPanel.ChartControl.ZoomY(0.8); }
        private void GlobalZoomYOut_Click(object sender, RoutedEventArgs e) { foreach (var h in _chartHosts) h.ChartPanel.ChartControl.ZoomY(1.25); }

        private void GlobalReset_Click(object sender, RoutedEventArgs e)
        {
            foreach (var h in _chartHosts) h.ChartPanel.ChartControl.ResetView();
            UpdateGlobalSliderUI();
        }

        private void GlobalAutoScroll_Changed(object sender, RoutedEventArgs e)
        {
            if (_isInternalViewUpdate) return;
            bool isAuto = ChkGlobalAutoScroll.IsChecked == true;
            foreach (var h in _chartHosts)
            {
                h.ChartPanel.Configuration.AutoScrollX = isAuto;
                // 同步更新每个图表面板上的 UI
                if (h.ChartPanel.ChkAutoScroll.IsChecked != isAuto)
                    h.ChartPanel.ChkAutoScroll.IsChecked = isAuto;
            }
        }

        // 全局连线功能
        private void GlobalConnect_Changed(object sender, RoutedEventArgs e)
        {
            bool isConnected = ChkGlobalConnect.IsChecked == true;
            foreach (var h in _chartHosts)
            {
                // 更新图表配置
                h.ChartPanel.Configuration.ConnectPoints = isConnected;

                // 同步更新每个图表自己的 UI 复选框状态
                if (h.ChartPanel.ChkConnect.IsChecked != isConnected)
                    h.ChartPanel.ChkConnect.IsChecked = isConnected;

                // 强制图表重绘以立即生效
                h.ChartPanel.ChartControl.InvalidateVisual();
            }
        }

        private void BtnStart_Click(object sender, RoutedEventArgs e)
        {
            if (int.TryParse(TxtRefreshFps.Text, out int fps) && fps > 0)
            {
                _targetFps = fps;
                SetupRenderTimer();
            }

            if (int.TryParse(TxtMaxDuration.Text, out int dur) && dur > 0)
            {
                int hz = int.TryParse(TxtSampleHz.Text, out int shz) ? shz : 100;
                _dataStore.Resize(dur, hz);
            }

            _dataReceivedOnce = false;
            _udpService.ListenAddress = TxtAddress.Text.Trim();
            if (int.TryParse(TxtPort.Text, out int port)) _udpService.ListenPort = port;
            _udpService.Start();

            // 记录启动时间
            _lastStartTime = DateTime.Now;

        }

        private void BtnStop_Click(object sender, RoutedEventArgs e) => _udpService.Stop();

        private void BtnReset_Click(object sender, RoutedEventArgs e)
        {
            if (MessageBox.Show("确定要重置所有遥测数据吗？\n图表配置将保留。", "确认重置", MessageBoxButton.YesNo) != MessageBoxResult.Yes) return;

            _dataStore.Clear();
            _dataReceivedOnce = false;
            foreach (var h in _chartHosts) h.ChartPanel.ChartControl.ResetView();
            foreach (var p in _detachedPanels) p.ChartControl.ResetView();
            UpdateGlobalSliderUI();
            TxtStatus.Text = "数据已重置";
        }

        private void Window_Closing(object sender, System.ComponentModel.CancelEventArgs e)
        {
            _renderTimer?.Stop(); _udpService.Dispose(); _simulator.Dispose();
            foreach (var w in _detachedWindows.ToList()) w.Close();
        }

        private void Window_KeyDown(object sender, KeyEventArgs e)
        {
            if (_isCapturingKey)
            {
                if (e.Key != Key.Escape && e.Key != Key.LeftAlt && e.Key != Key.RightAlt)
                {
                    _toggleListenKey = e.Key;
                    BtnSetShortcut.Content = $"快捷键: {_toggleListenKey}";
                    _isCapturingKey = false;

                    // 【关键修改】使用 ClearValue 恢复默认样式（带 Hover 效果）
                    BtnSetShortcut.ClearValue(StyleProperty);

                    TxtStatus.Text = $"监听快捷键已更改为: {_toggleListenKey}";
                }
                else if (e.Key == Key.Escape)
                {
                    _isCapturingKey = false;
                    BtnSetShortcut.Content = $"快捷键: {_toggleListenKey}";

                    // 【关键修改】同上
                    BtnSetShortcut.ClearValue(StyleProperty);
                }
                e.Handled = true;
                return;
            }

            // 监听 F8 (或自定义键) 的开启/停止逻辑
            if (e.Key == _toggleListenKey)
            {
                if (!_udpService.IsRunning)
                {
                    BtnStart_Click(null!, null!);
                }
                else
                {
                    // 只有在开始后 1 秒才允许通过按键停止，防止 F8 粘连
                    if ((DateTime.Now - _lastStartTime).TotalSeconds > 1)
                    {
                        BtnStop_Click(null!, null!);
                    }
                }
                e.Handled = true;
            }
        }

        // 添加设置快捷键按钮的点击事件
        private void BtnSetShortcut_Click(object sender, RoutedEventArgs e)
        {
            _isCapturingKey = true;
            BtnSetShortcut.Content = "按下按键...";
            BtnSetShortcut.Style = (Style)FindResource("AccentButton"); // 变成高亮色提示用户正在录入
            TxtStatus.Text = "请在键盘上按下您想要设置的快捷键...";
        }

        private void BtnSimulator_Click(object sender, RoutedEventArgs e)
        {
            if (_simulator.IsRunning)
            {
                _simulator.Stop();
                BtnSimulator.Content = "🎮 模拟器";
            }
            else
            {
                if (int.TryParse(TxtSampleHz.Text, out int hz)) _simulator.SendRateHz = hz;
                if (!_udpService.IsRunning) BtnStart_Click(null!, null!);
                _simulator.Start();
                BtnSimulator.Content = "⏹ 停止模拟";
            }
        }

        private async void BtnSave_Click(object sender, RoutedEventArgs e)
        {
            var dlg = new SaveFileDialog
            {
                Filter = "Forza遥测数据 (*.fjson)|*.fjson|所有文件 (*.*)|*.*",
                FileName = $"forza_{DateTime.Now:yyyyMMdd_HHmmss}"
            };
            if (dlg.ShowDialog() != true) return;

            try
            {
                TxtStatus.Text = "保存中...";
                IsEnabled = false;
                await DataPersistenceService.SaveAsync(dlg.FileName, _dataStore, _chartConfigs);
                TxtStatus.Text = $"已保存: {System.IO.Path.GetFileName(dlg.FileName)} ({_dataStore.Count:N0} 条)";
            }
            catch (Exception ex)
            {
                MessageBox.Show($"保存失败:\n{ex.Message}", "错误", MessageBoxButton.OK, MessageBoxImage.Error);
                TxtStatus.Text = "保存失败";
            }
            finally { IsEnabled = true; }
        }

        private async void BtnLoad_Click(object sender, RoutedEventArgs e)
        {
            var dlg = new OpenFileDialog { Filter = "Forza遥测数据 (*.fjson)|*.fjson|所有文件 (*.*)|*.*" };
            if (dlg.ShowDialog() != true) return;

            try
            {
                TxtStatus.Text = "读取中...";
                IsEnabled = false;
                var data = await DataPersistenceService.LoadAsync(dlg.FileName);
                if (data == null) { TxtStatus.Text = "文件为空"; return; }

                _dataStore.LoadData(data.Snapshots);

                // 清理现有图表
                foreach (var h in _chartHosts.ToList()) h.ChartPanel.Cleanup();
                _chartHosts.Clear(); _chartConfigs.Clear(); ChartContainer.Children.Clear();
                foreach (var w in _detachedWindows.ToList()) w.Close();
                _detachedWindows.Clear(); _detachedPanels.Clear();

                if (data.Charts.Count > 0)
                {
                    foreach (var c in data.Charts) AddChartToMainWindow(c);
                }

                foreach (var h in _chartHosts) h.ChartPanel.ChartControl.ResetView();
                TxtStatus.Text = $"已读取: {data.Snapshots.Length:N0} 条 ({data.SaveTime:yyyy-MM-dd HH:mm:ss})";
            }
            catch (Exception ex)
            {
                MessageBox.Show($"读取失败:\n{ex.Message}", "错误", MessageBoxButton.OK, MessageBoxImage.Error);
                TxtStatus.Text = "读取失败";
            }
            finally { IsEnabled = true; UpdateEmptyState(); }
        }

        private void BtnMergeCharts_Click(object sender, RoutedEventArgs e)
        {
            var mainConfigs = _chartHosts.Select(h => h.ChartPanel.Configuration).ToList();
            if (mainConfigs.Count < 2)
            {
                MessageBox.Show("当前窗口至少需要两个图表才能合并。", "提示", MessageBoxButton.OK, MessageBoxImage.Information);
                return;
            }

            var existingNames = _chartConfigs.Select(c => c.Title).ToList();
            var dlg = new MergeChartsDialog(mainConfigs, existingNames) { Owner = this };

            if (dlg.ShowDialog() == true && dlg.MergedConfig != null)
            {
                // Remove selected charts
                foreach (var id in dlg.SelectedChartIds)
                {
                    var host = _chartHosts.FirstOrDefault(h => h.ChartId == id);
                    if (host != null)
                    {
                        host.ChartPanel.Cleanup();
                        _chartHosts.Remove(host);
                        ChartContainer.Children.Remove(host);
                    }
                    var configToRemove = _chartConfigs.FirstOrDefault(c => c.Id == id);
                    if (configToRemove != null) _chartConfigs.Remove(configToRemove);
                }

                AddChartToMainWindow(dlg.MergedConfig);
                TxtStatus.Text = "已合并图表";
            }
        }
    }
}
```

---

### MainWindow_patch_notes.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\MainWindow_patch_notes.cs`

```
/* ================================================================
   MainWindow.xaml.cs — 批次2 补丁说明
   (小改动，无需重新生成全文)
   ================================================================

1. 新增字段（在类字段区，与 _isCapturingKey 相邻）
──────────────────────────────────────────────────
   private double _currentGlobalTimeSec = 0;   // 当前全局时间（秒，相对基准时间戳）


2. 修改 SetupRenderTimer → Tick 委托
在 foreach (var h in _chartHosts) h.ChartPanel.Refresh(); 之后追加：
──────────────────────────────────────────────────────────────────
   // 把当前全局时间广播给所有支持高亮的图表
   PropagateGlobalTime();


3. 新增辅助方法 PropagateGlobalTime()
（放在 UpdateGlobalSliderUI() 方法附近）
──────────────────────────────────────
   private void PropagateGlobalTime()
   {
       // 全局时间 = 当前鼠标悬停的十字准线时间（若有），否则取 slider 值
       double gTime = _crosshairService.IsActive
           ? (_crosshairService.CurrentTimeSec ?? _currentGlobalTimeSec)
           : _currentGlobalTimeSec;

       foreach (var h in _chartHosts)
           h.ChartPanel.ChartControl.SetGlobalTime(gTime);

       foreach (var p in _detachedPanels)
           p.ChartControl.SetGlobalTime(gTime);
   }


4. 修改 GlobalXSlider_ValueChanged
将 slider 值写入 _currentGlobalTimeSec，并立即推送给图表：
──────────────────────────────────────────────────────────────
   在方法末尾（TxtGlobalTime.Text = ... 行之后）追加：
   _currentGlobalTimeSec = newMin;
   PropagateGlobalTime();


5. 无需改动 XAML
   ChkHighlight 已在 ChartConfigDialog.xaml 中，
   MainWindow 通过 ChartConfiguration.HighlightCurrentTime 字段传递给 ChartControl，
   ChartControl.SetGlobalTime() 里检查该字段后决定是否重绘。

================================================================ */

```

---

### MergeChartsDialog.xaml

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\MergeChartsDialog.xaml`

```
<Window x:Class="ForzaMonitor.MergeChartsDialog"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="合并图表" Width="480" Height="460"
        WindowStartupLocation="CenterOwner"
        ResizeMode="NoResize"
        Background="{StaticResource PrimaryBackgroundBrush}">

    <Grid Margin="16">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <TextBlock Grid.Row="0" Text="选择要合并的图表（至少两个）" FontSize="16" FontWeight="SemiBold"
                   Foreground="{StaticResource AccentBrush}" Margin="0,0,0,8"/>

        <!-- 全选控制 -->
        <CheckBox x:Name="ChkSelectAll" Grid.Row="1" Content="全选" Margin="0,0,0,8" 
                  Foreground="{StaticResource PrimaryTextBrush}" Click="ChkSelectAll_Click"/>

        <Border Grid.Row="2" Background="{StaticResource SecondaryBackgroundBrush}" CornerRadius="6"
                BorderBrush="{StaticResource BorderBrush}" BorderThickness="1" Padding="8">
            <ScrollViewer VerticalScrollBarVisibility="Auto">
                <StackPanel x:Name="ChartList" Margin="4"/>
            </ScrollViewer>
        </Border>

        <StackPanel Grid.Row="3" Margin="0,10,0,0" Orientation="Horizontal">
            <TextBlock Text="合并名称: " VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}" FontSize="14"/>
            <TextBox x:Name="TxtMergeName" Width="240" Height="28" VerticalContentAlignment="Center" FontSize="13" 
                     ToolTip="若为空，则自动命名为“合并图表 n”"/>
        </StackPanel>

        <StackPanel Grid.Row="4" Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,12,0,0">
            <Button Content="取消" Click="Cancel_Click" Width="80"/>
            <Button Content="合并" Click="Merge_Click" Style="{StaticResource AccentButton}" Width="80"/>
        </StackPanel>
    </Grid>
</Window>
```

---

### MergeChartsDialog.xaml.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\MergeChartsDialog.xaml.cs`

```
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using ForzaMonitor.Models;

namespace ForzaMonitor
{
    public partial class MergeChartsDialog : Window
    {
        private readonly List<ChartConfiguration> _charts;
        private readonly List<string> _existingNames;
        private readonly Dictionary<string, CheckBox> _checkboxes = new();

        public ChartConfiguration? MergedConfig { get; private set; }
        public List<string> SelectedChartIds { get; } = new();

        public MergeChartsDialog(List<ChartConfiguration> charts, List<string> existingNames)
        {
            InitializeComponent();
            _charts = charts;
            _existingNames = existingNames;
            PopulateCharts();
        }

        private void PopulateCharts()
        {
            foreach (var chart in _charts)
            {
                string title = string.IsNullOrEmpty(chart.Title) ? "未命名图表" : chart.Title;

                var panel = new StackPanel { Orientation = Orientation.Horizontal };
                foreach (var series in chart.DataSeries)
                {
                    var dot = new System.Windows.Shapes.Ellipse
                    {
                        Width = 10,
                        Height = 10,
                        Margin = new Thickness(0, 0, 3, 0),
                        Fill = new SolidColorBrush(Color.FromArgb(series.Color.Alpha, series.Color.Red, series.Color.Green, series.Color.Blue))
                    };
                    panel.Children.Add(dot);
                }

                panel.Children.Add(new TextBlock
                {
                    Text = title,
                    Foreground = new SolidColorBrush(Color.FromRgb(0xCD, 0xD6, 0xF4)),
                    FontSize = 14,
                    VerticalAlignment = VerticalAlignment.Center,
                    Margin = new Thickness(4, 0, 0, 0)
                });

                var cb = new CheckBox
                {
                    Content = panel,
                    Tag = chart.Id,
                    Margin = new Thickness(0, 4, 0, 4),
                    IsChecked = false // 默认不全选
                };

                cb.Click += (s, e) => UpdateSelectAllState();

                _checkboxes[chart.Id] = cb;
                ChartList.Children.Add(cb);
            }
        }

        private void ChkSelectAll_Click(object sender, RoutedEventArgs e)
        {
            bool selectAll = ChkSelectAll.IsChecked == true;
            foreach (var cb in _checkboxes.Values) cb.IsChecked = selectAll;
        }

        private void UpdateSelectAllState()
        {
            if (_checkboxes.Values.All(cb => cb.IsChecked == true)) ChkSelectAll.IsChecked = true;
            else if (_checkboxes.Values.All(cb => cb.IsChecked == false)) ChkSelectAll.IsChecked = false;
            else ChkSelectAll.IsChecked = null; // 半选状态
        }

        // 修改 GetUniqueName 方法
        private string GetUniqueName(string baseName)
        {
            int i = 1;
            while (_existingNames.Contains($"{baseName} {i}"))
            {
                i++;
            }
            return $"{baseName} {i}";
        }

        private void Merge_Click(object sender, RoutedEventArgs e)
        {
            var selectedIds = _checkboxes.Where(kv => kv.Value.IsChecked == true).Select(kv => kv.Key).ToList();
            if (selectedIds.Count < 2)
            {
                MessageBox.Show("请至少选择两个图表进行合并。", "提示", MessageBoxButton.OK, MessageBoxImage.Warning);
                return;
            }

            MergedConfig = new ChartConfiguration
            {
                Title = string.IsNullOrWhiteSpace(TxtMergeName.Text) ? GetUniqueName("合并图表") : TxtMergeName.Text.Trim()
            };

            foreach (var id in selectedIds)
            {
                var chart = _charts.FirstOrDefault(c => c.Id == id);
                if (chart != null)
                {
                    foreach (var series in chart.DataSeries) MergedConfig.DataSeries.Add(series.Clone());
                }
                SelectedChartIds.Add(id);
            }
            DialogResult = true;
        }

        private void Cancel_Click(object sender, RoutedEventArgs e) => DialogResult = false;
    }
}
```

---

### NewChartDialog.xaml

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\NewChartDialog.xaml`

```
<Window x:Class="ForzaMonitor.NewChartDialog"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="新建图表" Width="560" Height="600"
        WindowStartupLocation="CenterOwner"
        ResizeMode="NoResize"
        Background="{StaticResource PrimaryBackgroundBrush}">

    <Grid Margin="16">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <TextBlock Grid.Row="0" Text="新建图表" FontSize="18" FontWeight="Bold"
                   Foreground="{StaticResource AccentBrush}" Margin="0,0,0,12"/>

        <!-- Custom Selection -->
        <GroupBox Grid.Row="1" Header="选择数据类型">
            <ScrollViewer VerticalScrollBarVisibility="Auto">
                <StackPanel x:Name="DataTypeList" Margin="4"/>
            </ScrollViewer>
        </GroupBox>

        <!-- Options -->
        <StackPanel Grid.Row="2" Margin="0,10,0,0">
            <StackPanel Orientation="Horizontal" Margin="0,3">
                <TextBlock Text="图表名称: " VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}" FontSize="14"/>
                <TextBox x:Name="TxtChartName" Width="250" Height="28" VerticalContentAlignment="Center" FontSize="13" 
                         ToolTip="若为空，将自动根据数据类型递增命名（如：油门 1）"/>
            </StackPanel>
            
            <StackPanel Orientation="Horizontal" Margin="0,6">
                <CheckBox x:Name="ChkMerge" Content="合并选中的数据到同一个图表" IsChecked="False"
                          Foreground="{StaticResource PrimaryTextBrush}" VerticalAlignment="Center" Margin="0,0,0,0" FontSize="13"/>
            </StackPanel>

            <StackPanel Orientation="Horizontal" Margin="0,6">
                <TextBlock Text="展示方式: " VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}" FontSize="14"/>
                <RadioButton x:Name="RbSameWindow" Content="当前窗口" IsChecked="True" GroupName="DisplayMode"
                             Foreground="{StaticResource PrimaryTextBrush}" VerticalAlignment="Center" Margin="0,0,16,0" FontSize="13"/>
                <RadioButton x:Name="RbNewWindow" Content="新窗口" GroupName="DisplayMode"
                             Foreground="{StaticResource PrimaryTextBrush}" VerticalAlignment="Center" FontSize="13"/>
            </StackPanel>
        </StackPanel>

        <!-- Buttons -->
        <StackPanel Grid.Row="3" Orientation="Horizontal" HorizontalAlignment="Right" Margin="0,12,0,0">
            <Button Content="取消" Click="Cancel_Click" Width="80"/>
            <Button Content="创建" Click="Create_Click" Style="{StaticResource AccentButton}" Width="80"/>
        </StackPanel>
    </Grid>
</Window>
```

---

### NewChartDialog.xaml.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\NewChartDialog.xaml.cs`

```
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;
using ForzaMonitor.Models;

namespace ForzaMonitor
{
    public partial class NewChartDialog : Window
    {
        public List<ChartConfiguration> ResultConfigs { get; private set; } = new();
        public bool OpenInNewWindow { get; private set; }

        private readonly Dictionary<ChartDataType, CheckBox> _checkboxes = new();
        private readonly List<string> _existingNames;

        public NewChartDialog(List<string> existingNames)
        {
            InitializeComponent();
            _existingNames = existingNames;
            PopulateDataTypes();
        }

        private void PopulateDataTypes()
        {
            var dataTypes = Enum.GetValues<ChartDataType>();
            foreach (var dt in dataTypes)
            {
                var skColor = ChartDataTypeHelper.GetDefaultColor(dt);
                var wpfColor = Color.FromArgb(skColor.Alpha, skColor.Red, skColor.Green, skColor.Blue);

                var panel = new StackPanel { Orientation = Orientation.Horizontal };
                panel.Children.Add(new System.Windows.Shapes.Rectangle
                {
                    Width = 14,
                    Height = 14,
                    Margin = new Thickness(0, 0, 8, 0),
                    RadiusX = 2,
                    RadiusY = 2,
                    Fill = new SolidColorBrush(wpfColor)
                });
                panel.Children.Add(new TextBlock
                {
                    Text = ChartDataTypeHelper.GetDisplayName(dt),
                    VerticalAlignment = VerticalAlignment.Center,
                    Foreground = new SolidColorBrush(Color.FromRgb(0xCD, 0xD6, 0xF4)),
                    FontSize = 14
                });

                var cb = new CheckBox
                {
                    Content = panel,
                    Tag = dt,
                    Margin = new Thickness(0, 3, 0, 3)
                };
                _checkboxes[dt] = cb;
                DataTypeList.Children.Add(cb);
            }
        }

        private string GetUniqueName(string baseName)
        {
            int i = 1;
            // 循环查找直到找到一个不存在的名字，例如 "速度 1", "速度 2"
            while (_existingNames.Contains($"{baseName} {i}"))
            {
                i++;
            }
            string finalName = $"{baseName} {i}";
            _existingNames.Add(finalName); // 占位，防止本次批量创建时重复
            return finalName;
        }

        private void Create_Click(object sender, RoutedEventArgs e)
        {
            var selected = _checkboxes
                .Where(kv => kv.Value.IsChecked == true)
                .Select(kv => kv.Key)
                .ToList();

            if (selected.Count == 0)
            {
                MessageBox.Show("请至少选择一个数据类型。", "提示", MessageBoxButton.OK, MessageBoxImage.Warning);
                return;
            }

            ResultConfigs.Clear();
            bool merge = ChkMerge.IsChecked == true;
            string customTitle = TxtChartName.Text.Trim();

            if (merge)
            {
                var config = new ChartConfiguration();
                foreach (var dt in selected)
                    config.DataSeries.Add(new DataSeriesConfig(dt));

                config.Title = string.IsNullOrWhiteSpace(customTitle) ? GetUniqueName("合并图表") : customTitle;
                ResultConfigs.Add(config);
            }
            else
            {
                foreach (var dt in selected)
                {
                    var config = new ChartConfiguration();
                    config.DataSeries.Add(new DataSeriesConfig(dt));

                    if (!string.IsNullOrWhiteSpace(customTitle) && selected.Count == 1)
                        config.Title = customTitle;
                    else
                        config.Title = GetUniqueName(ChartDataTypeHelper.GetShortName(dt));

                    ResultConfigs.Add(config);
                }
            }

            OpenInNewWindow = RbNewWindow.IsChecked == true;
            DialogResult = true;
        }

        private void Cancel_Click(object sender, RoutedEventArgs e) => DialogResult = false;
    }
}
```

---

### ChartConfigDialog.xaml

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\ChartConfigDialog.xaml`

```
<Window x:Class="ForzaMonitor.Controls.ChartConfigDialog"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="图表设置" Width="560" Height="640"
        WindowStartupLocation="CenterOwner"
        ResizeMode="NoResize"
        Background="{StaticResource PrimaryBackgroundBrush}">

    <Grid Margin="16">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <!-- Title -->
        <TextBlock Grid.Row="0" Text="图表配置" FontSize="16" FontWeight="SemiBold"
                   Foreground="{StaticResource AccentBrush}" Margin="0,0,0,12"/>

        <!-- Chart name -->
        <StackPanel Grid.Row="1" Orientation="Horizontal" Margin="0,0,0,8">
            <TextBlock Text="图表名称: " VerticalAlignment="Center"
                       Foreground="{StaticResource SecondaryTextBrush}" FontSize="14"/>
            <TextBox x:Name="TxtTitle" Width="300" Height="28"
                     VerticalContentAlignment="Center" FontSize="13"/>
        </StackPanel>

        <!-- Series list -->
        <GroupBox Grid.Row="2" Header="数据系列" Margin="0,4">
            <ScrollViewer VerticalScrollBarVisibility="Auto">
                <StackPanel x:Name="SeriesList" Margin="4"/>
            </ScrollViewer>
        </GroupBox>

        <!-- Display options -->
        <GroupBox Grid.Row="3" Header="显示选项" Margin="0,4">
            <WrapPanel Margin="4">
                <CheckBox x:Name="ChkConnect"    Content="连线"           Margin="0,2,12,2"/>
                <CheckBox x:Name="ChkAutoScroll" Content="跟随(自动滚动)" Margin="0,2,12,2"/>
                <Separator Style="{x:Null}" Width="1"
                           Background="{StaticResource BorderBrush}" Margin="4,2"/>
                <CheckBox x:Name="ChkShowLap"    Content="显示圈时"       Margin="8,2,12,2"/>
                <CheckBox x:Name="ChkShowTS"     Content="显示时间戳"     Margin="0,2,12,2"/>
                <CheckBox x:Name="ChkShowRace"   Content="显示赛时"       Margin="0,2,12,2"/>
                <Separator Style="{x:Null}" Width="1"
                           Background="{StaticResource BorderBrush}" Margin="4,2"/>
                <!-- NEW: highlight current global time -->
                <CheckBox x:Name="ChkHighlight"  Content="高亮当前时间点" Margin="8,2,0,2"
                          ToolTip="在图表上用竖线高亮当前全局时间刻度，样式与鼠标悬停相同"/>
            </WrapPanel>
        </GroupBox>

        <!-- Buttons -->
        <StackPanel Grid.Row="4" Orientation="Horizontal"
                    HorizontalAlignment="Right" Margin="0,12,0,0">
            <Button Content="取消" Click="Cancel_Click" Width="80"/>
            <Button Content="应用" Click="Apply_Click"
                    Style="{StaticResource AccentButton}" Width="80"/>
        </StackPanel>
    </Grid>
</Window>

```

---

### ChartConfigDialog.xaml.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\ChartConfigDialog.xaml.cs`

```
using ForzaMonitor.Helpers;
using ForzaMonitor.Models;
using SkiaSharp;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;

namespace ForzaMonitor.Controls
{
    /// <summary>
    /// Chart configuration dialog.
    ///
    /// Batch-2 additions vs original
    /// ────────────────────────────────
    /// • UseAltUnit checkbox per series (mph / HP / G / °F / lb-ft)
    /// • DisableSegmentColors checkbox per series
    /// • Segment-color editor (add / remove / edit threshold + colour)
    /// • HighlightCurrentTime checkbox at chart level
    /// </summary>
    public partial class ChartConfigDialog : Window
    {
        private readonly ChartConfiguration    _config;
        private readonly List<SeriesEditorRow> _seriesRows = new();

        public ChartConfiguration ResultConfig => _config;

        public ChartConfigDialog(ChartConfiguration config)
        {
            InitializeComponent();

            // Deep-clone so we don't mutate the live config until Apply is clicked
            _config = new ChartConfiguration
            {
                Id                   = config.Id,
                Title                = config.Title,
                ConnectPoints        = config.ConnectPoints,
                AutoScrollX          = config.AutoScrollX,
                ShowLapTime          = config.ShowLapTime,
                ShowTimestamp        = config.ShowTimestamp,
                ShowRaceTime         = config.ShowRaceTime,
                HighlightCurrentTime = config.HighlightCurrentTime,
                ViewXMin             = config.ViewXMin,
                ViewXMax             = config.ViewXMax,
            };
            foreach (var s in config.DataSeries)
                _config.DataSeries.Add(s.Clone());

            LoadUI();
        }

        // ─────────────────────────────────────────────────────────────────
        private void LoadUI()
        {
            TxtTitle.Text            = _config.Title;
            ChkConnect.IsChecked     = _config.ConnectPoints;
            ChkAutoScroll.IsChecked  = _config.AutoScrollX;
            ChkShowLap.IsChecked     = _config.ShowLapTime;
            ChkShowTS.IsChecked      = _config.ShowTimestamp;
            ChkShowRace.IsChecked    = _config.ShowRaceTime;
            ChkHighlight.IsChecked   = _config.HighlightCurrentTime;

            SeriesList.Children.Clear();
            _seriesRows.Clear();
            foreach (var series in _config.DataSeries)
                AddSeriesRow(series);
        }

        private void AddSeriesRow(DataSeriesConfig series)
        {
            var row = new SeriesEditorRow(series, this);
            _seriesRows.Add(row);
            SeriesList.Children.Add(row.Container);
        }

        // Called from SeriesEditorRow to open the colour picker
        public void PickColorFor(DataSeriesConfig series, Border colorPreview)
        {
            var dlg = new ColorPickerDialog(series.Color) { Owner = this };
            if (dlg.ShowDialog() == true)
            {
                series.Color = dlg.SelectedColor;
                colorPreview.Background = SkColorToBrush(series.Color);
            }
        }

        private void Apply_Click(object sender, RoutedEventArgs e)
        {
            _config.Title                = TxtTitle.Text.Trim();
            _config.ConnectPoints        = ChkConnect.IsChecked     == true;
            _config.AutoScrollX          = ChkAutoScroll.IsChecked  == true;
            _config.ShowLapTime          = ChkShowLap.IsChecked      == true;
            _config.ShowTimestamp        = ChkShowTS.IsChecked        == true;
            _config.ShowRaceTime         = ChkShowRace.IsChecked      == true;
            _config.HighlightCurrentTime = ChkHighlight.IsChecked    == true;

            foreach (var row in _seriesRows)
                row.ApplyToSeries();

            DialogResult = true;
        }

        private void Cancel_Click(object sender, RoutedEventArgs e) => DialogResult = false;

        // ─────────────────────────────────────────────────────────────────
        // Colour utility
        // ─────────────────────────────────────────────────────────────────
        internal static SolidColorBrush SkColorToBrush(SKColor c) =>
            new(Color.FromArgb(c.Alpha, c.Red, c.Green, c.Blue));

        // ─────────────────────────────────────────────────────────────────
        // Inner class: one row in the series list
        // ─────────────────────────────────────────────────────────────────
        public class SeriesEditorRow
        {
            public Border Container { get; }

            private readonly DataSeriesConfig  _series;
            private readonly TextBox           _txtYMin;
            private readonly TextBox           _txtYMax;
            private readonly CheckBox          _chkVisible;
            private readonly CheckBox          _chkAltUnit;
            private readonly CheckBox          _chkDisableSeg;
            private readonly StackPanel        _segEditorPanel;
            private readonly List<SegmentRow>  _segRows = new();

            public SeriesEditorRow(DataSeriesConfig series, ChartConfigDialog parent)
            {
                _series = series;

                Container = new Border
                {
                    Background      = new SolidColorBrush(Color.FromRgb(0x2A, 0x2A, 0x3C)),
                    CornerRadius    = new CornerRadius(4),
                    Padding         = new Thickness(8, 6, 8, 6),
                    Margin          = new Thickness(0, 2, 0, 2),
                    BorderBrush     = new SolidColorBrush(Color.FromRgb(0x45, 0x47, 0x5A)),
                    BorderThickness = new Thickness(1)
                };

                var outer = new StackPanel();

                // ── Row 1: visible + colour swatch + name + alt-unit ──────
                var row1 = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(0, 0, 0, 4) };

                _chkVisible = new CheckBox
                {
                    IsChecked = series.Visible,
                    VerticalAlignment = VerticalAlignment.Center,
                    Margin = new Thickness(0, 0, 6, 0)
                };
                row1.Children.Add(_chkVisible);

                var colorPreview = new Border
                {
                    Width = 20, Height = 20, CornerRadius = new CornerRadius(3),
                    Background      = SkColorToBrush(series.Color),
                    Margin          = new Thickness(0, 0, 8, 0),
                    Cursor          = Cursors.Hand,
                    BorderBrush     = new SolidColorBrush(Color.FromRgb(0x58, 0x5B, 0x70)),
                    BorderThickness = new Thickness(1),
                    ToolTip = "点击更换颜色"
                };
                colorPreview.MouseLeftButtonDown += (_, _) => parent.PickColorFor(_series, colorPreview);
                row1.Children.Add(colorPreview);

                row1.Children.Add(new TextBlock
                {
                    Text = ChartDataTypeHelper.GetDisplayName(series.DataType),
                    Foreground = new SolidColorBrush(Color.FromRgb(0xCD, 0xD6, 0xF4)),
                    VerticalAlignment = VerticalAlignment.Center,
                    FontSize = 13
                });

                // Alt-unit checkbox (only visible if the type supports it)
                if (ChartDataTypeHelper.HasAltUnit(series.DataType))
                {
                    string altLabel = ChartDataTypeHelper.GetUnitLabel(series.DataType, true);
                    _chkAltUnit = new CheckBox
                    {
                        Content = $"  显示{altLabel}",
                        IsChecked = series.UseAltUnit,
                        VerticalAlignment = VerticalAlignment.Center,
                        Foreground = new SolidColorBrush(Color.FromRgb(0xA6, 0xAD, 0xC8)),
                        FontSize = 12,
                        Margin = new Thickness(12, 0, 0, 0)
                    };
                    row1.Children.Add(_chkAltUnit);
                }

                outer.Children.Add(row1);

                // ── Row 2: Y range ────────────────────────────────────────
                var row2 = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(0, 0, 0, 4) };

                row2.Children.Add(MkLabel("  Y范围: "));
                _txtYMin = MkTextBox(series.YMin.ToString("F1"), 60);
                row2.Children.Add(_txtYMin);
                row2.Children.Add(MkLabel(" ~ "));
                _txtYMax = MkTextBox(series.YMax.ToString("F1"), 60);
                row2.Children.Add(_txtYMax);

                var (defMin, defMax) = ChartDataTypeHelper.GetDefaultRange(series.DataType, series.UseAltUnit);
                row2.Children.Add(new TextBlock
                {
                    Text = $"  (默认: {defMin:F0}~{defMax:F0})",
                    Foreground = new SolidColorBrush(Color.FromRgb(0x58, 0x5B, 0x70)),
                    VerticalAlignment = VerticalAlignment.Center,
                    FontSize = 11
                });

                outer.Children.Add(row2);

                // ── Row 3: segment colours ────────────────────────────────
                bool hasDefaultSeg = ChartDataTypeHelper.GetDefaultSegmentColors(series.DataType) != null;

                _chkDisableSeg = new CheckBox
                {
                    Content = "禁用分段颜色（使用纯色）",
                    IsChecked = series.DisableSegmentColors,
                    Foreground = new SolidColorBrush(Color.FromRgb(0xA6, 0xAD, 0xC8)),
                    FontSize = 12,
                    Margin = new Thickness(0, 2, 0, 2),
                    Visibility = hasDefaultSeg ? Visibility.Visible : Visibility.Collapsed
                };
                outer.Children.Add(_chkDisableSeg);

                // Segment editor panel
                _segEditorPanel = new StackPanel { Margin = new Thickness(4, 2, 0, 2) };

                var segHeader = new StackPanel { Orientation = Orientation.Horizontal, Margin = new Thickness(0, 4, 0, 2) };
                segHeader.Children.Add(new TextBlock
                {
                    Text = "分段颜色 (阈值 → 颜色):",
                    Foreground = new SolidColorBrush(Color.FromRgb(0xA6, 0xAD, 0xC8)),
                    FontSize = 12,
                    VerticalAlignment = VerticalAlignment.Center
                });

                var btnAddSeg = new Button
                {
                    Content = "+ 添加",
                    Padding = new Thickness(6, 2, 6, 2),
                    FontSize = 11,
                    Margin = new Thickness(8, 0, 0, 0)
                };
                btnAddSeg.Click += (_, _) => AddSegmentRow(new SegmentColorEntry(0f, new SKColor(0x89, 0xB4, 0xFA)), parent);
                segHeader.Children.Add(btnAddSeg);

                var btnResetSeg = new Button
                {
                    Content = "↺ 恢复默认",
                    Padding = new Thickness(6, 2, 6, 2),
                    FontSize = 11,
                    Margin = new Thickness(4, 0, 0, 0)
                };
                btnResetSeg.Click += (_, _) => ResetToDefaultSegments(parent);
                segHeader.Children.Add(btnResetSeg);

                var btnClearSeg = new Button
                {
                    Content = "✕ 清空",
                    Padding = new Thickness(6, 2, 6, 2),
                    FontSize = 11,
                    Margin = new Thickness(4, 0, 0, 0)
                };
                btnClearSeg.Click += (_, _) => { _segRows.Clear(); _segEditorPanel.Children.Clear(); };
                segHeader.Children.Add(btnClearSeg);

                _segEditorPanel.Children.Add(segHeader);

                // Populate existing custom segments (or defaults as preview)
                var initSegments = series.SegmentColors != null && series.SegmentColors.Count > 0
                    ? series.SegmentColors
                    : (ChartDataTypeHelper.GetDefaultSegmentColors(series.DataType) ?? new List<SegmentColorEntry>());

                foreach (var seg in initSegments)
                    AddSegmentRow(seg.Clone(), parent);

                outer.Children.Add(_segEditorPanel);
                Container.Child = outer;
            }

            // ── Segment row builder ───────────────────────────────────────
            private void AddSegmentRow(SegmentColorEntry seg, ChartConfigDialog parent)
            {
                var sr = new SegmentRow(seg, parent, () =>
                {
                    // remove callback
                    _segRows.Remove(_segRows.First(r => r.Entry == seg));
                    // remove its container from panel
                    var toRemove = _segEditorPanel.Children
                        .OfType<StackPanel>()
                        .FirstOrDefault(p => p.Tag == seg);
                    if (toRemove != null) _segEditorPanel.Children.Remove(toRemove);
                });
                _segRows.Add(sr);
                _segEditorPanel.Children.Add(sr.Row);
            }

            private void ResetToDefaultSegments(ChartConfigDialog parent)
            {
                _segRows.Clear();
                // Remove all StackPanel children except the header (index 0)
                while (_segEditorPanel.Children.Count > 1)
                    _segEditorPanel.Children.RemoveAt(1);

                var defaults = ChartDataTypeHelper.GetDefaultSegmentColors(_series.DataType);
                if (defaults == null) return;
                foreach (var seg in defaults)
                    AddSegmentRow(seg.Clone(), parent);
            }

            public void ApplyToSeries()
            {
                _series.Visible            = _chkVisible.IsChecked  == true;
                _series.DisableSegmentColors = _chkDisableSeg?.IsChecked == true;
                _series.UseAltUnit         = _chkAltUnit?.IsChecked   == true;

                if (double.TryParse(_txtYMin.Text, out double yMin)) _series.YMin = yMin;
                if (double.TryParse(_txtYMax.Text, out double yMax)) _series.YMax = yMax;

                // Collect segment rows sorted ascending by threshold
                if (_segRows.Count > 0)
                {
                    _series.SegmentColors = _segRows
                        .Select(r => r.GetEntry())
                        .OrderBy(s => s.Threshold)
                        .ToList();
                }
                else
                {
                    _series.SegmentColors = null;
                }
            }

            // ── UI factories ──────────────────────────────────────────────
            private static TextBlock MkLabel(string text) => new()
            {
                Text = text,
                Foreground = new SolidColorBrush(Color.FromRgb(0xA6, 0xAD, 0xC8)),
                VerticalAlignment = VerticalAlignment.Center,
                FontSize = 12
            };

            private static TextBox MkTextBox(string text, double width) => new()
            {
                Text = text,
                Width = width,
                Height = 24,
                FontSize = 12,
                VerticalContentAlignment = VerticalAlignment.Center,
                HorizontalContentAlignment = HorizontalAlignment.Center
            };
        }

        // ─────────────────────────────────────────────────────────────────
        // One segment-colour row
        // ─────────────────────────────────────────────────────────────────
        private class SegmentRow
        {
            public StackPanel     Row   { get; }
            public SegmentColorEntry Entry { get; }

            private readonly TextBox _txtThreshold;
            private readonly Border  _colorPreview;
            private          SKColor _color;

            public SegmentRow(SegmentColorEntry entry, ChartConfigDialog parent, Action onRemove)
            {
                Entry  = entry;
                _color = entry.Color;

                Row = new StackPanel
                {
                    Orientation = Orientation.Horizontal,
                    Margin      = new Thickness(0, 1, 0, 1),
                    Tag         = entry
                };

                Row.Children.Add(new TextBlock
                {
                    Text = "≥ ",
                    Foreground = new SolidColorBrush(Color.FromRgb(0x6C, 0x70, 0x86)),
                    VerticalAlignment = VerticalAlignment.Center,
                    FontSize = 12
                });

                _txtThreshold = new TextBox
                {
                    Text = entry.Threshold.ToString("F2"),
                    Width = 60, Height = 24,
                    FontSize = 12,
                    VerticalContentAlignment = VerticalAlignment.Center,
                    HorizontalContentAlignment = HorizontalAlignment.Center
                };
                Row.Children.Add(_txtThreshold);

                Row.Children.Add(new TextBlock
                {
                    Text = "  →  ",
                    Foreground = new SolidColorBrush(Color.FromRgb(0x6C, 0x70, 0x86)),
                    VerticalAlignment = VerticalAlignment.Center,
                    FontSize = 12
                });

                _colorPreview = new Border
                {
                    Width = 20, Height = 20, CornerRadius = new CornerRadius(3),
                    Background      = SkColorToBrush(_color),
                    Cursor          = Cursors.Hand,
                    BorderBrush     = new SolidColorBrush(Color.FromRgb(0x58, 0x5B, 0x70)),
                    BorderThickness = new Thickness(1),
                    Margin          = new Thickness(4, 0, 4, 0),
                    ToolTip         = "点击更换颜色"
                };
                _colorPreview.MouseLeftButtonDown += (_, _) =>
                {
                    var dlg = new ColorPickerDialog(_color) { Owner = parent };
                    if (dlg.ShowDialog() == true)
                    {
                        _color = dlg.SelectedColor;
                        _colorPreview.Background = SkColorToBrush(_color);
                    }
                };
                Row.Children.Add(_colorPreview);

                var btnDel = new Button
                {
                    Content = "✕",
                    Width = 22, Height = 22,
                    FontSize = 11,
                    Padding = new Thickness(0),
                    ToolTip = "删除此段"
                };
                btnDel.Click += (_, _) => onRemove();
                Row.Children.Add(btnDel);
            }

            public SegmentColorEntry GetEntry()
            {
                float.TryParse(_txtThreshold.Text, out float threshold);
                return new SegmentColorEntry(threshold, _color);
            }
        }
    }
}

```

---

### ChartControl.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\ChartControl.cs`

```
using ForzaMonitor.Helpers;
using ForzaMonitor.Models;
using ForzaMonitor.Services;
using SkiaSharp;
using SkiaSharp.Views.WPF;
using System.Windows;
using System.Windows.Input;
using System.Windows.Media;

namespace ForzaMonitor.Controls
{
    /// <summary>
    /// SkiaSharp-based chart control.
    ///
    /// Batch-2 additions
    /// ──────────────────
    /// • Universal segment-color rendering for all data types
    ///   (was hardcoded to slip types only)
    /// • UseAltUnit support  (mph / HP / G / °F / lb-ft)
    /// • Unit label in Y-axis header and crosshair tooltip
    /// • Global-time highlight band  (Config.HighlightCurrentTime)
    ///   exposed via SetGlobalTime() / ClearGlobalTime()
    /// • ResetView respects UseAltUnit when restoring Y range
    /// • Crosshair value tooltip now appends unit suffix
    /// </summary>
    public class ChartControl : SKElement
    {
        // ─────────────────────────────────────────────────────────────────
        // Layout constants
        // ─────────────────────────────────────────────────────────────────
        private const float MARGIN_LEFT             = 75f;
        private const float MARGIN_RIGHT_BASE       = 22f;
        private const float MARGIN_RIGHT_EXTRA_AXIS = 68f;
        private const float MARGIN_TOP              = 40f;
        private const float MARGIN_BOTTOM_BASE      = 34f;
        private const float X_AXIS_ROW_HEIGHT       = 18f;
        private const float POINT_RADIUS            = 2.0f;
        private const float LINE_WIDTH              = 1.5f;

        // ─────────────────────────────────────────────────────────────────
        // State
        // ─────────────────────────────────────────────────────────────────
        private TelemetryDataStore?   _dataStore;
        private CrosshairSyncService? _crosshairService;
        private ChartConfiguration    _config = new();

        private bool     _isDragging;
        private SKPoint  _lastDragPoint;
        private double   _crosshairTimeSec = -1;
        private bool     _showCrosshair;

        // Global-time highlight
        private double   _globalTimeSec = -1;
        private bool     _hasGlobalTime;

        // FPS counter
        private int      _frameCount;
        private DateTime _lastFpsMeasure = DateTime.UtcNow;
        public  double   CurrentFps { get; private set; }

        // ─────────────────────────────────────────────────────────────────
        // Cached paints
        // ─────────────────────────────────────────────────────────────────
        private SKPaint _gridPaint         = null!;
        private SKPaint _gridZeroPaint     = null!;
        private SKPaint _axisTextPaint     = null!;
        private SKPaint _titlePaint        = null!;
        private SKPaint _crosshairLinePaint= null!;
        private SKPaint _crosshairTextPaint= null!;
        private SKPaint _crosshairBgPaint  = null!;
        private SKPaint _chartAreaPaint    = null!;
        private SKPaint _crosshairDotStroke= null!;
        private SKPaint _legendBgPaint     = null!;
        private SKPaint _globalHighPaint   = null!;   // global-time highlight band
        private SKPaint _globalLinePaint   = null!;   // global-time vertical line

        private readonly Dictionary<uint, SKPaint> _fillCache   = new();
        private readonly Dictionary<uint, SKPaint> _strokeCache = new();
        private readonly SKPath _drawPath = new();    // reusable to reduce GC pressure

        // Point / value buffers
        private SKPoint[] _ptBuf  = new SKPoint[16384];
        private float[]   _valBuf = new float  [16384];

        // ─────────────────────────────────────────────────────────────────
        // Public API
        // ─────────────────────────────────────────────────────────────────
        public ChartConfiguration Config
        {
            get => _config;
            set { _config = value; InvalidateVisual(); }
        }

        public event Action? OnRequestConfigDialog;
        public event Action? OnRequestDelete;
        public event Action? OnRequestDetach;
        /// <summary>Fired when the user scrolls/zooms so MainWindow can sync the global slider.</summary>
        public event Action? OnViewChanged;

        // ─────────────────────────────────────────────────────────────────
        // Construction / init
        // ─────────────────────────────────────────────────────────────────
        public ChartControl()
        {
            ClipToBounds = true;
            Focusable    = true;
            InitPaints();

            MouseMove  += OnMMove;
            MouseDown  += OnMDown;
            MouseUp    += OnMUp;
            MouseWheel += OnMWheel;
            MouseLeave += OnMLeave;
        }

        public void Initialize(TelemetryDataStore dataStore, CrosshairSyncService crosshairService)
        {
            _dataStore        = dataStore;
            _crosshairService = crosshairService;
            _crosshairService.OnCrosshairChanged += OnExtCrosshair;
        }

        public void Cleanup()
        {
            if (_crosshairService != null)
                _crosshairService.OnCrosshairChanged -= OnExtCrosshair;
        }

        // ─────────────────────────────────────────────────────────────────
        // Global-time API (called by MainWindow / playback)
        // ─────────────────────────────────────────────────────────────────
        /// <summary>Update the global-time cursor; drawn when Config.HighlightCurrentTime is true.</summary>
        public void SetGlobalTime(double relativeTimeSec)
        {
            _globalTimeSec = relativeTimeSec;
            _hasGlobalTime = true;
            if (_config.HighlightCurrentTime) InvalidateVisual();
        }

        public void ClearGlobalTime()
        {
            _hasGlobalTime = false;
            if (_config.HighlightCurrentTime) InvalidateVisual();
        }

        // ─────────────────────────────────────────────────────────────────
        // External crosshair (from other charts via CrosshairSyncService)
        // ─────────────────────────────────────────────────────────────────
        private void OnExtCrosshair(double? t)
        {
            if (_crosshairService?.SourceChartId == _config.Id) return;
            _showCrosshair = t.HasValue;
            if (t.HasValue) _crosshairTimeSec = t.Value;
            InvalidateVisual();
        }

        // ─────────────────────────────────────────────────────────────────
        // Paint initialisation
        // ─────────────────────────────────────────────────────────────────
        private void InitPaints()
        {
            var tf = SkiaFontHelper.GetChineseTypeface();

            _chartAreaPaint     = new SKPaint { Color = new SKColor(0x20, 0x20, 0x32), Style = SKPaintStyle.Fill };
            _gridPaint          = new SKPaint { Color = new SKColor(0x38, 0x38, 0x4A, 0x70), StrokeWidth = 1,    Style = SKPaintStyle.Stroke, IsAntialias = false };
            _gridZeroPaint      = new SKPaint { Color = new SKColor(0x58, 0x5B, 0x70, 0xB0), StrokeWidth = 1.5f, Style = SKPaintStyle.Stroke, IsAntialias = false };
            _axisTextPaint      = new SKPaint { Color = new SKColor(0xA6, 0xAD, 0xC8), TextSize = 11.5f, IsAntialias = true, Typeface = tf, SubpixelText = true, LcdRenderText = true };
            _titlePaint         = new SKPaint { Color = new SKColor(0xCD, 0xD6, 0xF4), TextSize = 14,    IsAntialias = true, Typeface = tf, FakeBoldText = true,  SubpixelText = true };
            _crosshairLinePaint = new SKPaint { Color = new SKColor(0xF9, 0xE2, 0xAF, 0xB0), StrokeWidth = 1, Style = SKPaintStyle.Stroke, IsAntialias = false };
            _crosshairTextPaint = new SKPaint { Color = new SKColor(0xF9, 0xE2, 0xAF), TextSize = 12, IsAntialias = true, Typeface = tf, SubpixelText = true };
            _crosshairBgPaint   = new SKPaint { Color = new SKColor(0x1E, 0x1E, 0x2E, 0xE8), Style = SKPaintStyle.Fill };
            _crosshairDotStroke = new SKPaint { Color = SKColors.White, StrokeWidth = 1.5f, Style = SKPaintStyle.Stroke, IsAntialias = true };
            _legendBgPaint      = new SKPaint { Color = new SKColor(0x1E, 0x1E, 0x2E, 0xD0), Style = SKPaintStyle.Fill };

            // Global-time highlight: soft amber vertical band + bright line
            _globalHighPaint    = new SKPaint { Color = new SKColor(0xF5, 0xC2, 0xE7, 0x28), Style = SKPaintStyle.Fill };
            _globalLinePaint    = new SKPaint { Color = new SKColor(0xF5, 0xC2, 0xE7, 0xC0), StrokeWidth = 1.5f, Style = SKPaintStyle.Stroke, IsAntialias = false };
        }

        // ─────────────────────────────────────────────────────────────────
        // Paint cache helpers
        // ─────────────────────────────────────────────────────────────────
        private SKPaint GetFill(SKColor c)
        {
            uint k = (uint)c;
            if (!_fillCache.TryGetValue(k, out var p))
                _fillCache[k] = p = new SKPaint { Color = c, Style = SKPaintStyle.Fill, IsAntialias = true };
            return p;
        }

        private SKPaint GetStroke(SKColor c, float w = LINE_WIDTH)
        {
            uint k = (uint)c ^ ((uint)(w * 1000) << 8);
            if (!_strokeCache.TryGetValue(k, out var p))
                _strokeCache[k] = p = new SKPaint { Color = c, StrokeWidth = w, Style = SKPaintStyle.Stroke, IsAntialias = true };
            return p;
        }

        // ─────────────────────────────────────────────────────────────────
        // Layout helpers
        // ─────────────────────────────────────────────────────────────────
        private float MR() =>
            _config.DataSeries.Count <= 1
                ? MARGIN_RIGHT_BASE
                : MARGIN_RIGHT_BASE + (_config.DataSeries.Count - 1) * MARGIN_RIGHT_EXTRA_AXIS;

        private float MB()
        {
            int r = (_config.ShowLapTime   ? 1 : 0)
                  + (_config.ShowTimestamp ? 1 : 0)
                  + (_config.ShowRaceTime  ? 1 : 0);
            return MARGIN_BOTTOM_BASE + Math.Max(r - 1, 0) * X_AXIS_ROW_HEIGHT;
        }

        private SKRect CR(SKImageInfo info) =>
            new(MARGIN_LEFT, MARGIN_TOP, info.Width - MR(), info.Height - MB());

        // ─────────────────────────────────────────────────────────────────
        // Main paint entry
        // ─────────────────────────────────────────────────────────────────
        protected override void OnPaintSurface(SkiaSharp.Views.Desktop.SKPaintSurfaceEventArgs e)
        {
            var canvas = e.Surface.Canvas;
            var info   = e.Info;

            // FPS measurement
            _frameCount++;
            var now = DateTime.UtcNow;
            double dt = (now - _lastFpsMeasure).TotalSeconds;
            if (dt >= 1.0) { CurrentFps = _frameCount / dt; _frameCount = 0; _lastFpsMeasure = now; }

            canvas.Clear(new SKColor(0x1E, 0x1E, 0x2E));

            var cr = CR(info);
            if (cr.Width <= 10 || cr.Height <= 10) return;

            canvas.DrawRect(cr, _chartAreaPaint);

            // Auto-scroll
            if (_config.AutoScrollX && _dataStore != null && _dataStore.Count > 0)
            {
                double latest = _dataStore.GetLatestTimeSec();
                double vr     = _config.ViewXMax - _config.ViewXMin;
                if (latest > _config.ViewXMax - vr * 0.02)
                {
                    _config.ViewXMax = latest + vr * 0.05;
                    _config.ViewXMin = _config.ViewXMax - vr;
                    OnViewChanged?.Invoke();
                }
            }

            double xRange = _config.ViewXMax - _config.ViewXMin;
            if (xRange <= 0) xRange = 1;

            DrawTitle(canvas, cr);
            DrawXGrid(canvas, cr, xRange);

            if (_config.DataSeries.Count > 0 && _config.DataSeries[0].Visible)
                DrawYGrid(canvas, cr, _config.DataSeries[0]);

            // ── Clipped drawing area ──────────────────────────────────────
            canvas.Save();
            canvas.ClipRect(cr);

            // Draw all series
            for (int si = 0; si < _config.DataSeries.Count; si++)
            {
                var s = _config.DataSeries[si];
                if (s.Visible) DrawSeriesData(canvas, cr, s, xRange);
            }

            // Global-time highlight (inside clip so it doesn't bleed into margins)
            if (_config.HighlightCurrentTime && _hasGlobalTime)
                DrawGlobalTimeHighlight(canvas, cr, xRange);

            // Crosshair
            if (_showCrosshair) DrawCrosshairLines(canvas, cr, xRange);

            canvas.Restore();
            // ── End clipped ───────────────────────────────────────────────

            // Y-axis labels (outside clip — they're in the margin)
            for (int si = 0; si < _config.DataSeries.Count; si++)
                if (_config.DataSeries[si].Visible)
                    DrawYAxisLabels(canvas, cr, _config.DataSeries[si], si);

            DrawXAxisLabels(canvas, cr, xRange);

            // Crosshair value tooltip (outside clip so it can extend into title)
            if (_showCrosshair) DrawCrosshairTooltips(canvas, cr, xRange);

            // Chart border
            using var bp = new SKPaint { Color = new SKColor(0x45, 0x47, 0x5A), StrokeWidth = 1, Style = SKPaintStyle.Stroke };
            canvas.DrawRect(cr, bp);

            if (_config.DataSeries.Count > 1) DrawLegend(canvas, cr);
        }

        // ─────────────────────────────────────────────────────────────────
        // Title
        // ─────────────────────────────────────────────────────────────────
        private void DrawTitle(SKCanvas c, SKRect cr)
        {
            string t = _config.Title;
            if (string.IsNullOrEmpty(t) && _config.DataSeries.Count > 0)
            {
                // Build title from series names + unit
                var vis = _config.DataSeries.Where(s => s.Visible).ToList();
                if (vis.Count == 1)
                {
                    string unit = ChartDataTypeHelper.GetUnitLabel(vis[0].DataType, vis[0].UseAltUnit);
                    t = ChartDataTypeHelper.GetShortName(vis[0].DataType);
                    if (!string.IsNullOrEmpty(unit)) t += $" ({unit})";
                }
                else
                {
                    t = string.Join(" | ", vis.Select(s => ChartDataTypeHelper.GetShortName(s.DataType)));
                }
            }
            if (!string.IsNullOrEmpty(t))
            {
                float tw = _titlePaint.MeasureText(t);
                c.DrawText(t, cr.Left + (cr.Width - tw) / 2, MARGIN_TOP - 14, _titlePaint);
            }
        }

        // ─────────────────────────────────────────────────────────────────
        // Grid lines
        // ─────────────────────────────────────────────────────────────────
        private void DrawXGrid(SKCanvas c, SKRect cr, double xRange)
        {
            double tick  = TimeFormatHelper.GetNiceTimeTickInterval(xRange, Math.Max(1, (int)(cr.Width / 90)));
            double start = Math.Ceiling(_config.ViewXMin / tick) * tick;
            for (double x = start; x <= _config.ViewXMax; x += tick)
            {
                float px = cr.Left + (float)((x - _config.ViewXMin) / xRange * cr.Width);
                if (px > cr.Left + 1 && px < cr.Right - 1)
                    c.DrawLine(px, cr.Top, px, cr.Bottom, _gridPaint);
            }
        }

        private void DrawYGrid(SKCanvas c, SKRect cr, DataSeriesConfig s)
        {
            double yr = s.YMax - s.YMin;
            if (yr <= 0) return;
            double tick  = TimeFormatHelper.GetNiceTickInterval(yr, Math.Max(1, (int)(cr.Height / 45)));
            double start = Math.Ceiling(s.YMin / tick) * tick;
            for (double y = start; y <= s.YMax; y += tick)
            {
                float py = cr.Bottom - (float)((y - s.YMin) / yr * cr.Height);
                if (py > cr.Top + 1 && py < cr.Bottom - 1)
                    c.DrawLine(cr.Left, py, cr.Right, py,
                        Math.Abs(y) < tick * 0.01 ? _gridZeroPaint : _gridPaint);
            }
        }

        // ─────────────────────────────────────────────────────────────────
        // Y-axis labels
        // ─────────────────────────────────────────────────────────────────
        private void DrawYAxisLabels(SKCanvas c, SKRect cr, DataSeriesConfig s, int ai)
        {
            double yr = s.YMax - s.YMin;
            if (yr <= 0) return;
            double tick  = TimeFormatHelper.GetNiceTickInterval(yr, Math.Max(1, (int)(cr.Height / 45)));
            double start = Math.Ceiling(s.YMin / tick) * tick;

            // Unit label string for axis header
            string unitStr = ChartDataTypeHelper.GetUnitLabel(s.DataType, s.UseAltUnit);
            string axisHeader = string.IsNullOrEmpty(unitStr)
                ? ChartDataTypeHelper.GetShortName(s.DataType)
                : $"{ChartDataTypeHelper.GetShortName(s.DataType)} ({unitStr})";

            if (ai == 0)
            {
                // Primary Y-axis (left side)
                for (double y = start; y <= s.YMax; y += tick)
                {
                    float py = cr.Bottom - (float)((y - s.YMin) / yr * cr.Height);
                    if (py < cr.Top || py > cr.Bottom) continue;
                    string lb = FmtY(y, yr);
                    c.DrawText(lb, cr.Left - _axisTextPaint.MeasureText(lb) - 6, py + 4, _axisTextPaint);
                }

                // Unit label at top-left of y axis
                using var unitPaint = SkiaFontHelper.CreateTextPaint(10.5f, new SKColor(0x6C, 0x70, 0x86));
                c.DrawText(unitStr, 2, cr.Top + 12, unitPaint);
            }
            else
            {
                // Additional right-side axes
                float xPos  = cr.Right + 8 + (ai - 1) * MARGIN_RIGHT_EXTRA_AXIS;
                float lineX = xPos - 4;

                using var ap = new SKPaint { Color = s.Color.WithAlpha(0x80), StrokeWidth = 1, Style = SKPaintStyle.Stroke };
                c.DrawLine(lineX, cr.Top, lineX, cr.Bottom, ap);

                using var tp = SkiaFontHelper.CreateTextPaint(11.5f, s.Color);
                for (double y = start; y <= s.YMax; y += tick)
                {
                    float py = cr.Bottom - (float)((y - s.YMin) / yr * cr.Height);
                    if (py < cr.Top || py > cr.Bottom) continue;
                    c.DrawText(FmtY(y, yr), xPos, py + 4, tp);
                    c.DrawLine(lineX - 3, py, lineX, py, ap);
                }

                // Axis name + unit at top
                c.DrawText(axisHeader, xPos, cr.Top - 6, tp);
            }
        }

        private static string FmtY(double v, double range)
        {
            if (range >= 100) return v.ToString("F0");
            if (range >= 10)  return v.ToString("F1");
            return v.ToString("F2");
        }

        // ─────────────────────────────────────────────────────────────────
        // X-axis labels (three rows: Lap / Timestamp / RaceTime)
        // ─────────────────────────────────────────────────────────────────
        private void DrawXAxisLabels(SKCanvas c, SKRect cr, double xRange)
        {
            double tick  = TimeFormatHelper.GetNiceTimeTickInterval(xRange, Math.Max(1, (int)(cr.Width / 120)));
            double start = Math.Ceiling(_config.ViewXMin / tick) * tick;
            float  baseY = cr.Bottom + 16;

            for (double x = start; x <= _config.ViewXMax; x += tick)
            {
                float px = cr.Left + (float)((x - _config.ViewXMin) / xRange * cr.Width);
                if (px < cr.Left + 20 || px > cr.Right - 20) continue;

                int row = 0;
                if (_config.ShowLapTime)
                {
                    string lb = GetLapLabel(x);
                    if (lb.Length > 0)
                        c.DrawText(lb, px - _axisTextPaint.MeasureText(lb) / 2,
                                   baseY + row * X_AXIS_ROW_HEIGHT, _axisTextPaint);
                    row++;
                }
                if (_config.ShowTimestamp)
                {
                    string lb = TimeFormatHelper.FormatTimestamp(x);
                    c.DrawText(lb, px - _axisTextPaint.MeasureText(lb) / 2,
                               baseY + row * X_AXIS_ROW_HEIGHT, _axisTextPaint);
                    row++;
                }
                if (_config.ShowRaceTime)
                {
                    string lb = GetRaceLabel(x);
                    if (lb.Length > 0)
                        c.DrawText(lb, px - _axisTextPaint.MeasureText(lb) / 2,
                                   baseY + row * X_AXIS_ROW_HEIGHT, _axisTextPaint);
                }
            }
        }

        private string GetLapLabel(double t)
        {
            var s = _dataStore?.FindByRelativeTime(t);
            return s == null ? "" : TimeFormatHelper.FormatLapTime(s.LapNumber, s.CurrentLap);
        }

        private string GetRaceLabel(double t)
        {
            var s = _dataStore?.FindByRelativeTime(t);
            return s == null ? "" : TimeFormatHelper.FormatTime(s.CurrentRaceTime);
        }

        // ─────────────────────────────────────────────────────────────────
        // Series data rendering  ← CORE upgrade in Batch-2
        // ─────────────────────────────────────────────────────────────────
        private void DrawSeriesData(SKCanvas canvas, SKRect cr, DataSeriesConfig series, double xRange)
        {
            if (_dataStore == null || _dataStore.Count == 0) return;
            double yr = series.YMax - series.YMin;
            if (yr <= 0) return;

            int maxPts = Math.Min(3000, (int)cr.Width);
            var (data, count) = _dataStore.GetDownsampledData(_config.ViewXMin, _config.ViewXMax, maxPts);
            if (count == 0) return;

            uint  baseTS  = _dataStore.BaseTimestampMS;
            bool  connect = _config.ConnectPoints;
            bool  useAlt  = series.UseAltUnit;

            // Ensure buffers are big enough
            if (_ptBuf.Length < count)
            {
                _ptBuf  = new SKPoint[count + 256];
                _valBuf = new float  [count + 256];
            }

            float pxWidth  = cr.Width;
            float pxLeft   = cr.Left;
            float pxBottom = cr.Bottom;
            float pxHeight = cr.Height;

            int n = 0;
            for (int i = 0; i < count; i++)
            {
                var snap = data[i];
                if (snap == null) continue;

                double rt  = (snap.TimestampMS - baseTS) / 1000.0;
                float  px  = pxLeft   + (float)((rt  - _config.ViewXMin) / xRange * pxWidth);
                float  val = ChartDataTypeHelper.GetValue(snap, series.DataType, useAlt);
                float  py  = pxBottom - (float)((val - series.YMin)         / yr     * pxHeight);

                _ptBuf [n] = new SKPoint(px, py);
                _valBuf[n] = val;
                n++;
            }
            if (n == 0) return;

            var segments = series.EffectiveSegmentColors;
            bool hasSegments = segments != null && segments.Count > 0;

            if (connect)
            {
                if (hasSegments)
                    DrawSegmentedLine(canvas, n, segments!, series.Color);
                else
                    DrawSolidLine(canvas, n, series.Color);
            }
            else
            {
                // Dot mode
                if (hasSegments)
                {
                    for (int i = 0; i < n; i++)
                    {
                        var col = SegmentColorHelper.GetColor(_valBuf[i], segments, series.Color);
                        canvas.DrawCircle(_ptBuf[i], POINT_RADIUS, GetFill(col));
                    }
                }
                else
                {
                    var fp = GetFill(series.Color);
                    for (int i = 0; i < n; i++)
                        canvas.DrawCircle(_ptBuf[i], POINT_RADIUS, fp);
                }
            }
        }

        /// <summary>Draw a solid (single-colour) polyline.</summary>
        private void DrawSolidLine(SKCanvas canvas, int n, SKColor color)
        {
            _drawPath.Reset();
            _drawPath.MoveTo(_ptBuf[0]);
            for (int i = 1; i < n; i++) _drawPath.LineTo(_ptBuf[i]);
            canvas.DrawPath(_drawPath, GetStroke(color));
        }

        /// <summary>
        /// Draw a polyline that changes colour at segment thresholds.
        /// Groups consecutive same-colour segments into one path for efficiency.
        /// </summary>
        private void DrawSegmentedLine(
            SKCanvas canvas,
            int n,
            List<SegmentColorEntry> segments,
            SKColor fallback)
        {
            if (n < 2) return;

            // Build a per-path dictionary keyed by color uint
            // We flush each path group when the color changes or at end.
            var paths = new Dictionary<uint, SKPath>();
            SKPath? currentPath = null;
            SKColor currentColor = SegmentColorHelper.GetColor(_valBuf[0], segments, fallback);
            uint    currentKey   = (uint)currentColor;

            paths[currentKey] = currentPath = new SKPath();
            currentPath.MoveTo(_ptBuf[0]);

            for (int i = 1; i < n; i++)
            {
                SKColor col = SegmentColorHelper.GetColor(_valBuf[i], segments, fallback);
                uint    key = (uint)col;

                if (key != currentKey)
                {
                    // Bridge to new segment
                    currentPath.LineTo(_ptBuf[i]);

                    if (!paths.TryGetValue(key, out currentPath!))
                        paths[key] = currentPath = new SKPath();

                    // Begin new sub-path from previous point so line is continuous
                    currentPath.MoveTo(_ptBuf[i - 1]);
                    currentPath.LineTo(_ptBuf[i]);
                    currentKey   = key;
                    currentColor = col;
                }
                else
                {
                    currentPath.LineTo(_ptBuf[i]);
                }
            }

            foreach (var kv in paths)
            {
                if (!kv.Value.IsEmpty)
                    canvas.DrawPath(kv.Value, GetStroke(new SKColor(kv.Key)));
                kv.Value.Dispose();
            }
        }

        // ─────────────────────────────────────────────────────────────────
        // Global-time highlight
        // ─────────────────────────────────────────────────────────────────
        private void DrawGlobalTimeHighlight(SKCanvas canvas, SKRect cr, double xRange)
        {
            float px = cr.Left + (float)((_globalTimeSec - _config.ViewXMin) / xRange * cr.Width);
            if (px < cr.Left || px > cr.Right) return;

            // Soft band ±1 pixel wide
            var band = new SKRect(px - 2, cr.Top, px + 2, cr.Bottom);
            canvas.DrawRect(band, _globalHighPaint);
            canvas.DrawLine(px, cr.Top, px, cr.Bottom, _globalLinePaint);

            // Highlight dot on each series
            if (_dataStore == null) return;
            var snap = _dataStore.FindByRelativeTime(_globalTimeSec);
            if (snap == null) return;

            foreach (var s in _config.DataSeries)
            {
                if (!s.Visible) continue;
                double yr = s.YMax - s.YMin;
                if (yr <= 0) continue;
                float val = ChartDataTypeHelper.GetValue(snap, s.DataType, s.UseAltUnit);
                float py  = cr.Bottom - (float)((val - s.YMin) / yr * cr.Height);
                if (py < cr.Top || py > cr.Bottom) continue;

                canvas.DrawCircle(px, py, 5.5f, GetFill(s.Color.WithAlpha(0xB0)));
                canvas.DrawCircle(px, py, 5.5f, _crosshairDotStroke);
            }
        }

        // ─────────────────────────────────────────────────────────────────
        // Crosshair  –  split into line pass (clipped) + tooltip pass (unclipped)
        // ─────────────────────────────────────────────────────────────────
        private void DrawCrosshairLines(SKCanvas canvas, SKRect cr, double xRange)
        {
            if (_dataStore == null) return;
            float px = cr.Left + (float)((_crosshairTimeSec - _config.ViewXMin) / xRange * cr.Width);
            if (px < cr.Left || px > cr.Right) return;

            canvas.DrawLine(px, cr.Top, px, cr.Bottom, _crosshairLinePaint);

            var snap = _dataStore.FindByRelativeTime(_crosshairTimeSec);
            if (snap == null) return;

            foreach (var s in _config.DataSeries)
            {
                if (!s.Visible) continue;
                double yr = s.YMax - s.YMin;
                if (yr <= 0) continue;
                float val = ChartDataTypeHelper.GetValue(snap, s.DataType, s.UseAltUnit);
                float py  = cr.Bottom - (float)((val - s.YMin) / yr * cr.Height);

                if (py >= cr.Top && py <= cr.Bottom)
                {
                    canvas.DrawLine(cr.Left, py, cr.Right, py, _crosshairLinePaint);
                    canvas.DrawCircle(px, py, 5, GetFill(s.Color));
                    canvas.DrawCircle(px, py, 5, _crosshairDotStroke);
                }
            }
        }

        private void DrawCrosshairTooltips(SKCanvas canvas, SKRect cr, double xRange)
        {
            if (_dataStore == null) return;
            float px = cr.Left + (float)((_crosshairTimeSec - _config.ViewXMin) / xRange * cr.Width);
            if (px < cr.Left || px > cr.Right) return;

            var snap = _dataStore.FindByRelativeTime(_crosshairTimeSec);
            if (snap == null) return;

            float labelY = 0;
            foreach (var s in _config.DataSeries)
            {
                if (!s.Visible) continue;
                float val  = ChartDataTypeHelper.GetValue(snap, s.DataType, s.UseAltUnit);
                string unit = ChartDataTypeHelper.GetUnitLabel(s.DataType, s.UseAltUnit);

                string valStr = FmtY(val, s.YMax - s.YMin);
                string label  = _config.DataSeries.Count > 1
                    ? $"{ChartDataTypeHelper.GetShortName(s.DataType)}: {valStr} {unit}".TrimEnd()
                    : $"{valStr} {unit}".TrimEnd();

                float lw = _crosshairTextPaint.MeasureText(label);
                float lx = px + 12;
                float ly = cr.Top + 20 + labelY;
                if (lx + lw + 8 > cr.Right) lx = px - lw - 16;

                var bg = new SKRect(lx - 4, ly - 14, lx + lw + 5, ly + 4);
                canvas.DrawRoundRect(bg, 3, 3, _crosshairBgPaint);
                using var lp = SkiaFontHelper.CreateTextPaint(12, s.Color);
                canvas.DrawText(label, lx, ly, lp);
                labelY += 22;
            }
        }

        // ─────────────────────────────────────────────────────────────────
        // Legend (shown when chart has multiple series)
        // ─────────────────────────────────────────────────────────────────
        private void DrawLegend(SKCanvas canvas, SKRect cr)
        {
            float x = cr.Left + 10, y = cr.Top + 16;
            float totalW = 0;
            var vis = _config.DataSeries.Where(s => s.Visible).ToList();
            foreach (var s in vis)
            {
                string name  = ChartDataTypeHelper.GetShortName(s.DataType);
                string unit  = ChartDataTypeHelper.GetUnitLabel(s.DataType, s.UseAltUnit);
                string label = string.IsNullOrEmpty(unit) ? name : $"{name}({unit})";
                using var tp = SkiaFontHelper.CreateTextPaint(11, s.Color);
                totalW += tp.MeasureText(label) + 26;
            }

            canvas.DrawRoundRect(new SKRect(x - 6, y - 14, x + totalW + 2, y + 6), 4, 4, _legendBgPaint);

            foreach (var s in vis)
            {
                string name  = ChartDataTypeHelper.GetShortName(s.DataType);
                string unit  = ChartDataTypeHelper.GetUnitLabel(s.DataType, s.UseAltUnit);
                string label = string.IsNullOrEmpty(unit) ? name : $"{name}({unit})";
                canvas.DrawCircle(x, y - 3, 5, GetFill(s.Color));
                using var tp = SkiaFontHelper.CreateTextPaint(11, s.Color);
                canvas.DrawText(label, x + 10, y, tp);
                x += tp.MeasureText(label) + 26;
            }
        }

        // ─────────────────────────────────────────────────────────────────
        // Mouse interaction  (unchanged logic, kept in full for completeness)
        // ─────────────────────────────────────────────────────────────────
        private (float sx, float sy) DpiScale()
        {
            var d = VisualTreeHelper.GetDpi(this);
            return ((float)d.DpiScaleX, (float)d.DpiScaleY);
        }
        private SKPoint ToSk(Point p) { var (sx, sy) = DpiScale(); return new((float)p.X * sx, (float)p.Y * sy); }
        private SKRect  ChartRectMouse()
        {
            var (sx, sy) = DpiScale();
            return new(MARGIN_LEFT, MARGIN_TOP, (float)ActualWidth * sx - MR(), (float)ActualHeight * sy - MB());
        }

        private void OnMMove(object sender, MouseEventArgs e)
        {
            var sk = ToSk(e.GetPosition(this));
            var cr = ChartRectMouse();

            if (_isDragging)
            {
                bool isShift = Keyboard.IsKeyDown(Key.LeftShift) || Keyboard.IsKeyDown(Key.RightShift);
                if (isShift)
                {
                    float dy = sk.Y - _lastDragPoint.Y;
                    foreach (var s in _config.DataSeries)
                    {
                        double yr    = s.YMax - s.YMin;
                        double shift = (dy / cr.Height) * yr;
                        s.YMin += shift; s.YMax += shift;
                    }
                }
                else
                {
                    float  dx    = sk.X - _lastDragPoint.X;
                    double xr    = _config.ViewXMax - _config.ViewXMin;
                    double shift = -(dx / cr.Width) * xr;
                    _config.ViewXMin   += shift;
                    _config.ViewXMax   += shift;
                    _config.AutoScrollX = false;
                }
                _lastDragPoint = sk;
                InvalidateVisual();
                OnViewChanged?.Invoke();
                return;
            }

            if (sk.X >= cr.Left && sk.X <= cr.Right && sk.Y >= cr.Top && sk.Y <= cr.Bottom)
            {
                double xr = _config.ViewXMax - _config.ViewXMin;
                _crosshairTimeSec = _config.ViewXMin + ((sk.X - cr.Left) / cr.Width) * xr;
                _showCrosshair    = true;
                if (_crosshairService != null)
                {
                    _crosshairService.SourceChartId  = _config.Id;
                    _crosshairService.CurrentTimeSec = _crosshairTimeSec;
                }
                InvalidateVisual();
            }
            else if (_showCrosshair)
            {
                _showCrosshair = false;
                InvalidateVisual();
            }
        }

        private void OnMDown(object sender, MouseButtonEventArgs e)
        {
            if (e.LeftButton == MouseButtonState.Pressed)
            {
                _lastDragPoint = ToSk(e.GetPosition(this));
                _isDragging    = true;
                CaptureMouse();
                e.Handled = true;
            }
        }

        private void OnMUp(object sender, MouseButtonEventArgs e)
        {
            if (_isDragging) { _isDragging = false; ReleaseMouseCapture(); }
        }

        private void OnMWheel(object sender, MouseWheelEventArgs e)
        {
            var    sk     = ToSk(e.GetPosition(this));
            var    cr     = ChartRectMouse();
            double factor = e.Delta > 0 ? 0.85 : 1.15;
            bool   shift  = Keyboard.IsKeyDown(Key.LeftShift) || Keyboard.IsKeyDown(Key.RightShift);

            if (shift)
            {
                ZoomY(factor);
            }
            else
            {
                double xr = _config.ViewXMax - _config.ViewXMin;
                double mr = Math.Clamp((sk.X - cr.Left) / cr.Width, 0, 1);
                double mt = _config.ViewXMin + xr * mr;
                double nr = xr * factor;
                _config.ViewXMin    = mt - nr * mr;
                _config.ViewXMax    = mt + nr * (1 - mr);
                _config.AutoScrollX = false;
            }
            InvalidateVisual();
            OnViewChanged?.Invoke();
            e.Handled = true;
        }

        private void OnMLeave(object sender, MouseEventArgs e)
        {
            if (!_isDragging)
            {
                _showCrosshair = false;
                _crosshairService?.Clear();
                InvalidateVisual();
            }
        }

        // ─────────────────────────────────────────────────────────────────
        // Public zoom / view API (called by ChartPanel and MainWindow)
        // ─────────────────────────────────────────────────────────────────
        public void SetViewX(double min, double max)
        {
            _config.ViewXMin    = min;
            _config.ViewXMax    = max;
            _config.AutoScrollX = false;
            InvalidateVisual();
        }

        public void SetViewY(int seriesIdx, double min, double max)
        {
            if (seriesIdx >= 0 && seriesIdx < _config.DataSeries.Count)
            {
                _config.DataSeries[seriesIdx].YMin = min;
                _config.DataSeries[seriesIdx].YMax = max;
                InvalidateVisual();
            }
        }

        /// <summary>Reset view and restore default Y range (respects UseAltUnit).</summary>
        public void ResetView()
        {
            _config.ViewXMin    = 0;
            _config.ViewXMax    = 30;
            _config.AutoScrollX = true;
            foreach (var s in _config.DataSeries)
            {
                var (mn, mx) = ChartDataTypeHelper.GetDefaultRange(s.DataType, s.UseAltUnit);
                s.YMin = mn;
                s.YMax = mx;
            }
            InvalidateVisual();
            OnViewChanged?.Invoke();
        }

        public void ZoomX(double f)
        {
            double c = (_config.ViewXMax + _config.ViewXMin) / 2;
            double h = (_config.ViewXMax - _config.ViewXMin) / 2 * f;
            _config.ViewXMin    = c - h;
            _config.ViewXMax    = c + h;
            _config.AutoScrollX = false;
            InvalidateVisual();
            OnViewChanged?.Invoke();
        }

        public void ZoomY(double f)
        {
            foreach (var s in _config.DataSeries)
            {
                double c = (s.YMax + s.YMin) / 2;
                double h = (s.YMax - s.YMin) / 2 * f;
                s.YMin = c - h;
                s.YMax = c + h;
            }
            InvalidateVisual();
            OnViewChanged?.Invoke();
        }
    }
}

```

---

### ChartHostPanel.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\ChartHostPanel.cs`

```
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;

namespace ForzaMonitor.Controls
{
    public class ChartHostPanel : Border
    {
        private readonly ChartPanel _chartPanel;
        private readonly Border _resizeGrip;
        private readonly Border _gripVisual;
        private bool _isResizing;
        private double _resizeStartY;
        private double _resizeStartHeight;
        private const double MIN_HEIGHT = 150;
        private const double MAX_HEIGHT = 800;

        public ChartPanel ChartPanel => _chartPanel;
        public string ChartId => _chartPanel.Configuration.Id;

        public ChartHostPanel(ChartPanel chartPanel)
        {
            _chartPanel = chartPanel;
            Background = new SolidColorBrush(Color.FromRgb(0x1E, 0x1E, 0x2E));
            BorderBrush = new SolidColorBrush(Color.FromRgb(0x31, 0x32, 0x44));
            BorderThickness = new Thickness(0, 0, 0, 1);
            Margin = new Thickness(0, 0, 0, 1);

            var grid = new Grid();
            grid.RowDefinitions.Add(new RowDefinition { Height = new GridLength(1, GridUnitType.Star) });
            grid.RowDefinitions.Add(new RowDefinition { Height = GridLength.Auto });

            Grid.SetRow(_chartPanel, 0);
            grid.Children.Add(_chartPanel);

            _gripVisual = new Border
            {
                Width = 50,
                Height = 3,
                Background = new SolidColorBrush(Color.FromArgb(0x50, 0x58, 0x5B, 0x70)),
                CornerRadius = new CornerRadius(1.5),
                HorizontalAlignment = HorizontalAlignment.Center,
                VerticalAlignment = VerticalAlignment.Center
            };

            _resizeGrip = new Border
            {
                Height = 8,
                Background = Brushes.Transparent,
                Cursor = Cursors.SizeNS,
                ToolTip = "拖拽调整高度",
                Child = _gripVisual
            };
            _resizeGrip.MouseLeftButtonDown += Grip_Down;
            _resizeGrip.MouseMove += Grip_Move;
            _resizeGrip.MouseLeftButtonUp += Grip_Up;
            _resizeGrip.MouseEnter += (s, e) =>
                _gripVisual.Background = new SolidColorBrush(Color.FromRgb(0x89, 0xB4, 0xFA));
            _resizeGrip.MouseLeave += (s, e) =>
            {
                if (!_isResizing)
                    _gripVisual.Background = new SolidColorBrush(Color.FromArgb(0x50, 0x58, 0x5B, 0x70));
            };

            Grid.SetRow(_resizeGrip, 1);
            grid.Children.Add(_resizeGrip);

            Child = grid;
            Height = 308;
        }

        private void Grip_Down(object sender, MouseButtonEventArgs e)
        {
            _isResizing = true;
            _resizeStartY = e.GetPosition(this).Y;
            _resizeStartHeight = ActualHeight;
            _resizeGrip.CaptureMouse();
            e.Handled = true;
        }

        private void Grip_Move(object sender, MouseEventArgs e)
        {
            if (!_isResizing) return;
            double dy = e.GetPosition(this).Y - _resizeStartY;
            Height = Math.Clamp(_resizeStartHeight + dy, MIN_HEIGHT, MAX_HEIGHT);
            e.Handled = true;
        }

        private void Grip_Up(object sender, MouseButtonEventArgs e)
        {
            if (_isResizing)
            {
                _isResizing = false;
                _resizeGrip.ReleaseMouseCapture();
                _gripVisual.Background = new SolidColorBrush(Color.FromArgb(0x50, 0x58, 0x5B, 0x70));
                e.Handled = true;
            }
        }
    }
}
```

---

### ChartPanel.xaml

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\ChartPanel.xaml`

```
<UserControl x:Class="ForzaMonitor.Controls.ChartPanel"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
             xmlns:local="clr-namespace:ForzaMonitor.Controls">

    <Grid Background="{StaticResource SecondaryBackgroundBrush}">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <!-- Toolbar -->
        <Border Grid.Row="0" Background="{StaticResource TertiaryBackgroundBrush}"
                BorderBrush="{StaticResource BorderBrush}" BorderThickness="0,0,0,1" Padding="5,2">
            <DockPanel>
                <StackPanel DockPanel.Dock="Right" Orientation="Horizontal">
                    <Button Content="X−" Click="ZoomXOut_Click" ToolTip="横轴缩小" Width="28" Padding="0" FontSize="12"/>
                    <Button Content="X+" Click="ZoomXIn_Click" ToolTip="横轴放大" Width="28" Padding="0" FontSize="12"/>
                    <Button Content="Y−" Click="ZoomYOut_Click" ToolTip="纵轴缩小" Width="28" Padding="0" FontSize="12"/>
                    <Button Content="Y+" Click="ZoomYIn_Click" ToolTip="纵轴放大" Width="28" Padding="0" FontSize="12"/>
                    <Button Content="⟳" Click="ResetView_Click" ToolTip="重置视图" Width="28" Padding="0" FontSize="14"/>
                    <Separator Style="{x:Null}" Width="1" Background="{StaticResource BorderBrush}" Margin="3,3"/>
                    <CheckBox x:Name="ChkConnect" Content="连线" Checked="ConnectChanged" Unchecked="ConnectChanged"
                              VerticalAlignment="Center" FontSize="12"/>
                    <CheckBox x:Name="ChkAutoScroll" Content="跟随" IsChecked="True"
                              Checked="AutoScrollChanged" Unchecked="AutoScrollChanged"
                              VerticalAlignment="Center" Margin="5,0,0,0" FontSize="12"/>
                    <Separator Style="{x:Null}" Width="1" Background="{StaticResource BorderBrush}" Margin="3,3"/>
                    <Button Content="⚙" Click="OpenConfig_Click" ToolTip="图表设置" Width="26" Padding="0" FontSize="13"/>
                    <Button Content="✕" Click="Delete_Click" ToolTip="删除" Width="26" Padding="0" FontSize="11" Style="{StaticResource DangerButton}"/>
                </StackPanel>

                <TextBlock x:Name="TxtTitle" Text="图表" VerticalAlignment="Center" FontWeight="SemiBold" FontSize="13"
                           Foreground="{StaticResource AccentBrush}" Margin="4,0,0,0" TextTrimming="CharacterEllipsis"/>
            </DockPanel>
        </Border>

        <!-- Chart -->
        <local:ChartControl x:Name="Chart" Grid.Row="1"/>

        <!-- Bottom bar -->
        <Border Grid.Row="2" Background="{StaticResource TertiaryBackgroundBrush}"
                BorderBrush="{StaticResource BorderBrush}" BorderThickness="0,1,0,0" Padding="5,2">
            <DockPanel>
                <StackPanel DockPanel.Dock="Right" Orientation="Horizontal">
                    <TextBlock Text="Y: " Foreground="{StaticResource SecondaryTextBrush}" VerticalAlignment="Center" FontSize="12"/>
                    <TextBox x:Name="TxtYMin" Width="50" Height="22" FontSize="11" LostFocus="YRange_Apply" KeyDown="YRange_KeyDown" VerticalContentAlignment="Center" HorizontalContentAlignment="Center"/>
                    <TextBlock Text="~" Foreground="{StaticResource SecondaryTextBrush}" VerticalAlignment="Center" Margin="3,0"/>
                    <TextBox x:Name="TxtYMax" Width="50" Height="22" FontSize="11" LostFocus="YRange_Apply" KeyDown="YRange_KeyDown" VerticalContentAlignment="Center" HorizontalContentAlignment="Center"/>
                    <TextBlock x:Name="TxtYSeriesLabel" Text="" Foreground="{StaticResource SecondaryTextBrush}" VerticalAlignment="Center" Margin="4,0,0,0" FontSize="11"/>
                </StackPanel>

                <StackPanel Orientation="Horizontal">
                    <TextBlock Text="X: " Foreground="{StaticResource SecondaryTextBrush}" VerticalAlignment="Center" FontSize="12"/>
                    <CheckBox x:Name="ChkShowLap" Content="圈时" IsChecked="True" VerticalAlignment="Center" FontSize="11"/>
                    <CheckBox x:Name="ChkShowTS" Content="时间戳" IsChecked="True" VerticalAlignment="Center" Margin="4,0,0,0" FontSize="11"/>
                    <CheckBox x:Name="ChkShowRace" Content="赛时" VerticalAlignment="Center" Margin="4,0,0,0" FontSize="11"/>
                </StackPanel>
            </DockPanel>
        </Border>
    </Grid>
</UserControl>
```

---

### ChartPanel.xaml.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\ChartPanel.xaml.cs`

```
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using ForzaMonitor.Models;
using ForzaMonitor.Services;

namespace ForzaMonitor.Controls
{
    public partial class ChartPanel : UserControl
    {
        private ChartConfiguration _config = new();

        public ChartControl ChartControl => Chart;
        public ChartConfiguration Configuration
        {
            get => _config;
            set { _config = value; ApplyUI(); if (Chart != null) Chart.Config = _config; }
        }

        public event Action<ChartPanel>? OnRequestDelete;
        public event Action<ChartPanel>? OnRequestDetach;
        public event Action<ChartPanel>? OnConfigChanged;

        public ChartPanel()
        {
            InitializeComponent();
        }

        public void Initialize(TelemetryDataStore ds, CrosshairSyncService cs, ChartConfiguration config)
        {
            _config = config;
            if (Chart != null)
            {
                Chart.Initialize(ds, cs);
                Chart.Config = _config;
                Chart.OnRequestConfigDialog += OpenConfigDialog;
                Chart.OnRequestDelete += () => OnRequestDelete?.Invoke(this);
                Chart.OnRequestDetach += () => OnRequestDetach?.Invoke(this);
            }

            ChkShowLap.IsChecked = _config.ShowLapTime;
            ChkShowTS.IsChecked = _config.ShowTimestamp;
            ChkShowRace.IsChecked = _config.ShowRaceTime;

            ChkShowLap.Checked += XAxisDisplay_Changed; ChkShowLap.Unchecked += XAxisDisplay_Changed;
            ChkShowTS.Checked += XAxisDisplay_Changed; ChkShowTS.Unchecked += XAxisDisplay_Changed;
            ChkShowRace.Checked += XAxisDisplay_Changed; ChkShowRace.Unchecked += XAxisDisplay_Changed;

            ChkConnect.IsChecked = _config.ConnectPoints;
            ChkAutoScroll.IsChecked = _config.AutoScrollX;

            ChkConnect.Checked += ConnectChanged; ChkConnect.Unchecked += ConnectChanged;
            ChkAutoScroll.Checked += AutoScrollChanged; ChkAutoScroll.Unchecked += AutoScrollChanged;

            ApplyUI();
        }

        public void Refresh()
        {
            if (Chart != null) Chart.InvalidateVisual();
            SyncYToUI();
        }

        private void ApplyUI()
        {
            if (_config == null) return;
            TxtTitle.Text = string.IsNullOrEmpty(_config.Title) && _config.DataSeries.Count > 0
                ? ChartDataTypeHelper.GetDisplayName(_config.DataSeries[0].DataType) : _config.Title;
            SyncYToUI();
        }

        private void SyncYToUI()
        {
            if (_config == null || _config.DataSeries.Count == 0 || TxtYMin.IsFocused || TxtYMax.IsFocused) return;
            var p = _config.DataSeries[0];
            TxtYMin.Text = p.YMin.ToString("F1");
            TxtYMax.Text = p.YMax.ToString("F1");
            TxtYSeriesLabel.Text = _config.DataSeries.Count > 1 ? $"({ChartDataTypeHelper.GetShortName(p.DataType)})" : "";
        }

        private void ZoomXIn_Click(object sender, RoutedEventArgs e) => Chart?.ZoomX(0.8);
        private void ZoomXOut_Click(object sender, RoutedEventArgs e) => Chart?.ZoomX(1.25);
        private void ZoomYIn_Click(object sender, RoutedEventArgs e) { Chart?.ZoomY(0.8); SyncYToUI(); }
        private void ZoomYOut_Click(object sender, RoutedEventArgs e) { Chart?.ZoomY(1.25); SyncYToUI(); }
        private void ResetView_Click(object sender, RoutedEventArgs e) { Chart?.ResetView(); ApplyUI(); }

        private void ConnectChanged(object sender, RoutedEventArgs e) { if (_config != null) _config.ConnectPoints = ChkConnect.IsChecked == true; Chart?.InvalidateVisual(); }
        private void AutoScrollChanged(object sender, RoutedEventArgs e) { if (_config != null) _config.AutoScrollX = ChkAutoScroll.IsChecked == true; }

        private void XAxisDisplay_Changed(object sender, RoutedEventArgs e)
        {
            if (_config == null) return;
            _config.ShowLapTime = ChkShowLap.IsChecked == true;
            _config.ShowTimestamp = ChkShowTS.IsChecked == true;
            _config.ShowRaceTime = ChkShowRace.IsChecked == true;
            Chart?.InvalidateVisual();
        }

        private void YRange_Apply(object sender, RoutedEventArgs e) => TryApplyYRange();
        private void YRange_KeyDown(object sender, KeyEventArgs e) { if (e.Key == Key.Enter) { TryApplyYRange(); Keyboard.ClearFocus(); e.Handled = true; } }

        private void TryApplyYRange()
        {
            if (_config == null || _config.DataSeries.Count == 0) return;
            if (double.TryParse(TxtYMin.Text, out double mn) && double.TryParse(TxtYMax.Text, out double mx) && mn < mx)
            {
                _config.DataSeries[0].YMin = mn; _config.DataSeries[0].YMax = mx; Chart?.InvalidateVisual();
            }
        }

        private void OpenConfig_Click(object sender, RoutedEventArgs e) => OpenConfigDialog();
        private void OpenConfigDialog()
        {
            if (_config == null) return;
            var dlg = new ChartConfigDialog(_config) { Owner = Window.GetWindow(this) };
            if (dlg.ShowDialog() == true) { Configuration = dlg.ResultConfig; OnConfigChanged?.Invoke(this); }
        }

        private void Delete_Click(object sender, RoutedEventArgs e) { if (MessageBox.Show("确定删除?", "确认", MessageBoxButton.YesNo) == MessageBoxResult.Yes) OnRequestDelete?.Invoke(this); }
        public void Cleanup() => Chart?.Cleanup();
    }
}
```

---

### ColorPickerDialog.xaml

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\ColorPickerDialog.xaml`

```
<Window x:Class="ForzaMonitor.Controls.ColorPickerDialog"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Title="选择颜色" Width="400" Height="480"
        WindowStartupLocation="CenterOwner"
        ResizeMode="NoResize"
        Background="{StaticResource PrimaryBackgroundBrush}">

    <Grid Margin="16">
        <Grid.RowDefinitions>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="Auto"/>
            <RowDefinition Height="*"/>
            <RowDefinition Height="Auto"/>
        </Grid.RowDefinitions>

        <TextBlock Grid.Row="0" Text="自定义颜色" FontSize="16" FontWeight="SemiBold"
                   Foreground="{StaticResource AccentBrush}" Margin="0,0,0,12"/>

        <!-- Color preview -->
        <Border Grid.Row="1" Height="50" CornerRadius="6" Margin="0,0,0,12"
                BorderBrush="{StaticResource BorderBrush}" BorderThickness="1">
            <Border.Background>
                <SolidColorBrush x:Name="PreviewBrush" Color="#FF89B4FA"/>
            </Border.Background>
        </Border>

        <!-- R slider -->
        <Grid Grid.Row="2" Margin="0,4">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="30"/>
                <ColumnDefinition Width="*"/>
                <ColumnDefinition Width="50"/>
            </Grid.ColumnDefinitions>
            <TextBlock Text="R" Foreground="#FFF38BA8" FontWeight="Bold" VerticalAlignment="Center" FontSize="14"/>
            <Slider x:Name="SliderR" Grid.Column="1" Minimum="0" Maximum="255" Value="137"
                    VerticalAlignment="Center" ValueChanged="Slider_ValueChanged"/>
            <TextBox x:Name="TxtR" Grid.Column="2" Text="137" Width="45" Height="26"
                     VerticalContentAlignment="Center" HorizontalContentAlignment="Center"
                     TextChanged="TxtColor_TextChanged" FontSize="12"/>
        </Grid>

        <!-- G slider -->
        <Grid Grid.Row="3" Margin="0,4">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="30"/>
                <ColumnDefinition Width="*"/>
                <ColumnDefinition Width="50"/>
            </Grid.ColumnDefinitions>
            <TextBlock Text="G" Foreground="#FFA6E3A1" FontWeight="Bold" VerticalAlignment="Center" FontSize="14"/>
            <Slider x:Name="SliderG" Grid.Column="1" Minimum="0" Maximum="255" Value="180"
                    VerticalAlignment="Center" ValueChanged="Slider_ValueChanged"/>
            <TextBox x:Name="TxtG" Grid.Column="2" Text="180" Width="45" Height="26"
                     VerticalContentAlignment="Center" HorizontalContentAlignment="Center"
                     TextChanged="TxtColor_TextChanged" FontSize="12"/>
        </Grid>

        <!-- B slider -->
        <Grid Grid.Row="4" Margin="0,4">
            <Grid.ColumnDefinitions>
                <ColumnDefinition Width="30"/>
                <ColumnDefinition Width="*"/>
                <ColumnDefinition Width="50"/>
            </Grid.ColumnDefinitions>
            <TextBlock Text="B" Foreground="#FF89B4FA" FontWeight="Bold" VerticalAlignment="Center" FontSize="14"/>
            <Slider x:Name="SliderB" Grid.Column="1" Minimum="0" Maximum="255" Value="250"
                    VerticalAlignment="Center" ValueChanged="Slider_ValueChanged"/>
            <TextBox x:Name="TxtB" Grid.Column="2" Text="250" Width="45" Height="26"
                     VerticalContentAlignment="Center" HorizontalContentAlignment="Center"
                     TextChanged="TxtColor_TextChanged" FontSize="12"/>
        </Grid>

        <!-- Preset colors -->
        <GroupBox Grid.Row="5" Header="预设颜色" Margin="0,8,0,0">
            <WrapPanel x:Name="PresetPanel" Margin="4"/>
        </GroupBox>

        <!-- Hex input + buttons -->
        <DockPanel Grid.Row="6" Margin="0,12,0,0">
            <StackPanel DockPanel.Dock="Left" Orientation="Horizontal" VerticalAlignment="Center">
                <TextBlock Text="HEX: #" VerticalAlignment="Center" Foreground="{StaticResource SecondaryTextBrush}"/>
                <TextBox x:Name="TxtHex" Width="80" Height="28" VerticalContentAlignment="Center"
                         HorizontalContentAlignment="Center" TextChanged="TxtHex_TextChanged" FontSize="13"/>
            </StackPanel>
            <StackPanel DockPanel.Dock="Right" Orientation="Horizontal" HorizontalAlignment="Right">
                <Button Content="取消" Click="Cancel_Click" Width="70"/>
                <Button Content="确定" Click="Ok_Click" Style="{StaticResource AccentButton}" Width="70"/>
            </StackPanel>
        </DockPanel>
    </Grid>
</Window>
```

---

### ColorPickerDialog.xaml.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\ColorPickerDialog.xaml.cs`

```
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;
using SkiaSharp;

namespace ForzaMonitor.Controls
{
    public partial class ColorPickerDialog : Window
    {
        private bool _updating = false;
        public SKColor SelectedColor { get; private set; }

        private static readonly (string name, byte r, byte g, byte b)[] Presets = new[]
        {
            ("Rosewater", (byte)0xF5, (byte)0xE0, (byte)0xDC),
            ("Flamingo",  (byte)0xF2, (byte)0xCD, (byte)0xCD),
            ("Pink",      (byte)0xF5, (byte)0xC2, (byte)0xE7),
            ("Mauve",     (byte)0xCB, (byte)0xA6, (byte)0xF7),
            ("Red",       (byte)0xF3, (byte)0x8B, (byte)0xA8),
            ("Maroon",    (byte)0xEB, (byte)0xA0, (byte)0xAC),
            ("Peach",     (byte)0xFA, (byte)0xB3, (byte)0x87),
            ("Yellow",    (byte)0xF9, (byte)0xE2, (byte)0xAF),
            ("Green",     (byte)0xA6, (byte)0xE3, (byte)0xA1),
            ("Teal",      (byte)0x94, (byte)0xE2, (byte)0xD5),
            ("Sky",       (byte)0x89, (byte)0xDC, (byte)0xEB),
            ("Sapphire",  (byte)0x74, (byte)0xC7, (byte)0xEC),
            ("Blue",      (byte)0x89, (byte)0xB4, (byte)0xFA),
            ("Lavender",  (byte)0xB4, (byte)0xBE, (byte)0xFE),
            ("Orange",    (byte)0xFF, (byte)0xB8, (byte)0x6C),
            ("Lime",      (byte)0xC6, (byte)0xF0, (byte)0x68),
            ("Cyan",      (byte)0x00, (byte)0xE5, (byte)0xFF),
            ("White",     (byte)0xCD, (byte)0xD6, (byte)0xF4),
        };

        public ColorPickerDialog(SKColor initialColor)
        {
            _updating = true;
            InitializeComponent();
            SelectedColor = initialColor;

            SliderR.Value = initialColor.Red;
            SliderG.Value = initialColor.Green;
            SliderB.Value = initialColor.Blue;
            TxtR.Text = initialColor.Red.ToString();
            TxtG.Text = initialColor.Green.ToString();
            TxtB.Text = initialColor.Blue.ToString();
            TxtHex.Text = $"{initialColor.Red:X2}{initialColor.Green:X2}{initialColor.Blue:X2}";
            UpdatePreview();
            _updating = false;

            PopulatePresets();
        }

        private void PopulatePresets()
        {
            foreach (var (name, r, g, b) in Presets)
            {
                var border = new Border
                {
                    Width = 32,
                    Height = 32,
                    Margin = new Thickness(3),
                    CornerRadius = new CornerRadius(4),
                    Background = new SolidColorBrush(Color.FromRgb(r, g, b)),
                    BorderBrush = new SolidColorBrush(Color.FromRgb(0x45, 0x47, 0x5A)),
                    BorderThickness = new Thickness(1),
                    Cursor = Cursors.Hand,
                    ToolTip = name
                };

                border.MouseLeftButtonDown += (s, e) =>
                {
                    _updating = true;
                    SliderR.Value = r; SliderG.Value = g; SliderB.Value = b;
                    TxtR.Text = r.ToString(); TxtG.Text = g.ToString(); TxtB.Text = b.ToString();
                    TxtHex.Text = $"{r:X2}{g:X2}{b:X2}";
                    UpdatePreview();
                    _updating = false;
                };

                border.MouseEnter += (s, e) => border.BorderBrush = new SolidColorBrush(Colors.White);
                border.MouseLeave += (s, e) => border.BorderBrush = new SolidColorBrush(Color.FromRgb(0x45, 0x47, 0x5A));

                PresetPanel.Children.Add(border);
            }
        }

        private void Slider_ValueChanged(object sender, RoutedPropertyChangedEventArgs<double> e)
        {
            // 防空指针：防止 InitializeComponent 时控件尚未加载完全
            if (_updating || TxtR == null || TxtG == null || TxtB == null || TxtHex == null || PreviewBrush == null) return;
            _updating = true;

            byte r = (byte)SliderR.Value; byte g = (byte)SliderG.Value; byte b = (byte)SliderB.Value;
            TxtR.Text = r.ToString(); TxtG.Text = g.ToString(); TxtB.Text = b.ToString();
            TxtHex.Text = $"{r:X2}{g:X2}{b:X2}";
            UpdatePreview();

            _updating = false;
        }

        private void TxtColor_TextChanged(object sender, TextChangedEventArgs e)
        {
            if (_updating || SliderR == null || TxtHex == null) return;
            _updating = true;

            if (byte.TryParse(TxtR.Text, out byte r) && byte.TryParse(TxtG.Text, out byte g) && byte.TryParse(TxtB.Text, out byte b))
            {
                SliderR.Value = r; SliderG.Value = g; SliderB.Value = b;
                TxtHex.Text = $"{r:X2}{g:X2}{b:X2}";
                UpdatePreview();
            }

            _updating = false;
        }

        private void TxtHex_TextChanged(object sender, TextChangedEventArgs e)
        {
            if (_updating || SliderR == null) return;
            _updating = true;

            string hex = TxtHex.Text.Trim().TrimStart('#');
            if (hex.Length == 6)
            {
                try
                {
                    byte r = Convert.ToByte(hex.Substring(0, 2), 16);
                    byte g = Convert.ToByte(hex.Substring(2, 2), 16);
                    byte b = Convert.ToByte(hex.Substring(4, 2), 16);

                    SliderR.Value = r; SliderG.Value = g; SliderB.Value = b;
                    TxtR.Text = r.ToString(); TxtG.Text = g.ToString(); TxtB.Text = b.ToString();
                    UpdatePreview();
                }
                catch { }
            }

            _updating = false;
        }

        private void UpdatePreview()
        {
            byte r = (byte)SliderR.Value; byte g = (byte)SliderG.Value; byte b = (byte)SliderB.Value;
            PreviewBrush.Color = Color.FromRgb(r, g, b);
            SelectedColor = new SKColor(r, g, b);
        }

        private void Ok_Click(object sender, RoutedEventArgs e) => DialogResult = true;
        private void Cancel_Click(object sender, RoutedEventArgs e) => DialogResult = false;
    }
}
```

---

### Commands.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\Commands.cs`

```
using System.Windows.Input;

namespace ForzaMonitor.Controls
{
    public static class Commands
    {
        public static readonly RoutedUICommand SaveCommand = new("保存", "Save", typeof(Commands));
        public static readonly RoutedUICommand LoadCommand = new("读取", "Load", typeof(Commands));
        public static readonly RoutedUICommand NewChartCommand = new("新建图表", "NewChart", typeof(Commands));
    }
}
```

---

### EmptyStatePanel.xaml

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\EmptyStatePanel.xaml`

```
<UserControl x:Class="ForzaMonitor.Controls.EmptyStatePanel"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <Border Background="{StaticResource PrimaryBackgroundBrush}" Padding="40">
        <StackPanel HorizontalAlignment="Center" VerticalAlignment="Center">
            <TextBlock Text="ðŸ�Žï¸�" FontSize="48" HorizontalAlignment="Center" Margin="0,0,0,16"/>
            <TextBlock Text="Forza Monitor" FontSize="24" FontWeight="Bold"
                       Foreground="{StaticResource AccentBrush}" HorizontalAlignment="Center" Margin="0,0,0,8"/>
            <TextBlock Text="æž�é™�ç«žé€Ÿé�¥æµ‹æ•°æ�®å®žæ—¶ç›‘æŽ§" FontSize="15"
                       Foreground="{StaticResource SecondaryTextBrush}" HorizontalAlignment="Center" Margin="0,0,0,24"/>

            <Border Background="{StaticResource SecondaryBackgroundBrush}" CornerRadius="8" Padding="24,16" MaxWidth="500">
                <StackPanel>
                    <TextBlock Text="å¿«é€Ÿå¼€å§‹ï¼š" FontSize="14" FontWeight="SemiBold"
                               Foreground="{StaticResource PrimaryTextBrush}" Margin="0,0,0,8"/>
                    <TextBlock TextWrapping="Wrap" Foreground="{StaticResource SecondaryTextBrush}" FontSize="13" LineHeight="22">
                        <Run Text="1. ç‚¹å‡»"/>
                        <Run Text="ã€Œï¼‹ æ–°å»ºå›¾è¡¨ã€�" Foreground="{StaticResource AccentBrush}" FontWeight="SemiBold"/>
                        <Run Text="é€‰æ‹©è¦�ç›‘æµ‹çš„æ•°æ�®ç±»åž‹"/>
                        <LineBreak/>
                        <Run Text="2. åœ¨ Forza æ¸¸æˆ�è®¾ç½®ä¸­å¼€å�¯ Data Outï¼Œåœ°å�€è®¾ä¸º"/>
                        <Run Text=" 127.0.0.1:8000" Foreground="{StaticResource WarningBrush}"/>
                        <LineBreak/>
                        <Run Text="3. ç‚¹å‡»"/>
                        <Run Text="ã€Œâ–¶ å¼€å§‹ã€�" Foreground="{StaticResource SuccessBrush}" FontWeight="SemiBold"/>
                        <Run Text="å¼€å§‹ç›‘å�¬æ•°æ�®"/>
                        <LineBreak/>
                        <Run Text="4. æˆ–ç‚¹å‡»"/>
                        <Run Text="ã€ŒðŸŽ® æ¨¡æ‹Ÿå™¨ã€�" Foreground="{StaticResource PrimaryTextBrush}" FontWeight="SemiBold"/>
                        <Run Text="ä½¿ç”¨æ¨¡æ‹Ÿæ•°æ�®æµ‹è¯•"/>
                    </TextBlock>
                    <Separator Margin="0,12"/>
                    <TextBlock TextWrapping="Wrap" Foreground="{StaticResource BorderBrush}" FontSize="12" LineHeight="20">
                        <Run Text="ã€�å…¨å±€å¿«æ�·æ“�ä½œã€‘å�¯ä»¥ç‚¹å‡»å�³ä¸Šè§’ã€ŒâŒ¨ å¿«æ�·é”®ã€�æŸ¥çœ‹å®Œæ•´åˆ—è¡¨"/>
                        <LineBreak/>
                        <Run Text="å›¾è¡¨æ“�ä½œ: æ»šè½®=Xè½´ç¼©æ”¾ | Shift+æ»šè½®=Yè½´ç¼©æ”¾ | æ‹–æ‹½=ä¸Šä¸‹å·¦å�³å¹³ç§»"/>
                    </TextBlock>
                </StackPanel>
            </Border>
        </StackPanel>
    </Border>
</UserControl>
```

---

### EmptyStatePanel.xaml.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\EmptyStatePanel.xaml.cs`

```
using System.Windows.Controls;

namespace ForzaMonitor.Controls
{
    public partial class EmptyStatePanel : UserControl
    {
        public EmptyStatePanel()
        {
            InitializeComponent();
        }
    }
}
```

---

### LiveDataPanel.xaml

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\LiveDataPanel.xaml`

```
<UserControl x:Class="ForzaMonitor.Controls.LiveDataPanel"
             xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
             xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <Border Background="{StaticResource SecondaryBackgroundBrush}"
            BorderBrush="{StaticResource BorderBrush}" BorderThickness="1"
            CornerRadius="6" Padding="10,8" Margin="4">
        <Grid>
            <Grid.RowDefinitions>
                <RowDefinition Height="Auto"/>
                <RowDefinition Height="Auto"/>
                <RowDefinition Height="Auto"/>
            </Grid.RowDefinitions>

            <!-- Header -->
            <TextBlock Grid.Row="0" Text="实时数据" FontSize="14" FontWeight="SemiBold"
                       Foreground="{StaticResource AccentBrush}" Margin="0,0,0,6"/>

            <!-- Timing -->
            <Border Grid.Row="1" Background="{StaticResource TertiaryBackgroundBrush}"
                    CornerRadius="4" Padding="8,4" Margin="0,0,0,4">
                <Grid>
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="*"/>
                        <ColumnDefinition Width="*"/>
                    </Grid.ColumnDefinitions>
                    <Grid.RowDefinitions>
                        <RowDefinition Height="Auto"/>
                        <RowDefinition Height="Auto"/>
                    </Grid.RowDefinitions>

                    <StackPanel Grid.Row="0" Grid.Column="0" Margin="0,2">
                        <TextBlock Text="圈数" FontSize="11" Foreground="{StaticResource SecondaryTextBrush}"/>
                        <TextBlock x:Name="TxtLap" Text="—" FontSize="16" FontWeight="Bold" Foreground="{StaticResource PrimaryTextBrush}"/>
                    </StackPanel>
                    <StackPanel Grid.Row="0" Grid.Column="1" Margin="0,2">
                        <TextBlock Text="当前圈时" FontSize="11" Foreground="{StaticResource SecondaryTextBrush}"/>
                        <TextBlock x:Name="TxtLapTime" Text="—" FontSize="16" FontWeight="Bold" Foreground="{StaticResource WarningBrush}"/>
                    </StackPanel>
                    <StackPanel Grid.Row="1" Grid.Column="0" Margin="0,2">
                        <TextBlock Text="速度 (km/h)" FontSize="11" Foreground="{StaticResource SecondaryTextBrush}"/>
                        <TextBlock x:Name="TxtSpeed" Text="—" FontSize="20" FontWeight="Bold" Foreground="{StaticResource SuccessBrush}"/>
                    </StackPanel>
                    <StackPanel Grid.Row="1" Grid.Column="1" Margin="0,2">
                        <TextBlock Text="功率 (HP)" FontSize="11" Foreground="{StaticResource SecondaryTextBrush}"/>
                        <TextBlock x:Name="TxtPower" Text="—" FontSize="20" FontWeight="Bold" Foreground="#FFCBA6F7"/>
                    </StackPanel>
                </Grid>
            </Border>

            <!-- Values grid -->
            <Border Grid.Row="2" Background="{StaticResource TertiaryBackgroundBrush}"
                    CornerRadius="4" Padding="8,4">
                <Grid>
                    <Grid.ColumnDefinitions>
                        <ColumnDefinition Width="*"/>
                        <ColumnDefinition Width="*"/>
                    </Grid.ColumnDefinitions>
                    <Grid.RowDefinitions>
                        <RowDefinition Height="Auto"/>
                        <RowDefinition Height="Auto"/>
                        <RowDefinition Height="Auto"/>
                        <RowDefinition Height="Auto"/>
                        <RowDefinition Height="Auto"/>
                    </Grid.RowDefinitions>

                    <!-- Throttle Bar using ScaleTransform for accurate 0-100% mapping -->
                    <StackPanel Grid.Row="0" Grid.Column="0" Margin="0,2,8,2">
                        <TextBlock Text="油门" FontSize="11" Foreground="{StaticResource SecondaryTextBrush}"/>
                        <Grid Height="10" Margin="0,2,0,0">
                            <Border Background="#33A6E3A1" CornerRadius="2"/>
                            <!-- Container used to bind width -->
                            <Border x:Name="ThrottleContainer" Background="Transparent" CornerRadius="2">
                                <Border Background="#FFA6E3A1" CornerRadius="2" HorizontalAlignment="Left" 
                                        Width="{Binding ActualWidth, ElementName=ThrottleContainer}">
                                    <Border.RenderTransform>
                                        <ScaleTransform x:Name="ThrottleScale" ScaleX="0" CenterX="0"/>
                                    </Border.RenderTransform>
                                </Border>
                            </Border>
                        </Grid>
                    </StackPanel>

                    <!-- Brake Bar using ScaleTransform -->
                    <StackPanel Grid.Row="0" Grid.Column="1" Margin="0,2,0,2">
                        <TextBlock Text="刹车" FontSize="11" Foreground="{StaticResource SecondaryTextBrush}"/>
                        <Grid Height="10" Margin="0,2,0,0">
                            <Border Background="#33F38BA8" CornerRadius="2"/>
                            <Border x:Name="BrakeContainer" Background="Transparent" CornerRadius="2">
                                <Border Background="#FFF38BA8" CornerRadius="2" HorizontalAlignment="Left"
                                        Width="{Binding ActualWidth, ElementName=BrakeContainer}">
                                    <Border.RenderTransform>
                                        <ScaleTransform x:Name="BrakeScale" ScaleX="0" CenterX="0"/>
                                    </Border.RenderTransform>
                                </Border>
                            </Border>
                        </Grid>
                    </StackPanel>

                    <StackPanel Grid.Row="1" Grid.Column="0" Margin="0,4">
                        <TextBlock Text="水平G (m/s²)" FontSize="11" Foreground="{StaticResource SecondaryTextBrush}"/>
                        <TextBlock x:Name="TxtHorizG" Text="—" FontSize="14" Foreground="#FFFFB86C"/>
                    </StackPanel>
                    <StackPanel Grid.Row="1" Grid.Column="1" Margin="0,4">
                        <TextBlock Text="垂直G (m/s²)" FontSize="11" Foreground="{StaticResource SecondaryTextBrush}"/>
                        <TextBlock x:Name="TxtVertG" Text="—" FontSize="14" Foreground="#FFA6E3A1"/>
                    </StackPanel>

                    <TextBlock Grid.Row="2" Grid.ColumnSpan="2" Text="轮胎滑移率" FontSize="11"
                               Foreground="{StaticResource SecondaryTextBrush}" Margin="0,4,0,0"/>

                    <Grid Grid.Row="3" Grid.ColumnSpan="2" Margin="0,2">
                        <Grid.ColumnDefinitions>
                            <ColumnDefinition Width="*"/>
                            <ColumnDefinition Width="*"/>
                        </Grid.ColumnDefinitions>
                        <Grid.RowDefinitions>
                            <RowDefinition Height="Auto"/>
                            <RowDefinition Height="Auto"/>
                        </Grid.RowDefinitions>

                        <TextBlock x:Name="TxtSlipFL" Grid.Row="0" Grid.Column="0" Text="FL: —" FontSize="13" Margin="0,1"
                                   Foreground="#FF89DCEB"/>
                        <TextBlock x:Name="TxtSlipFR" Grid.Row="0" Grid.Column="1" Text="FR: —" FontSize="13" Margin="0,1"
                                   Foreground="#FF89DCEB"/>
                        <TextBlock x:Name="TxtSlipRL" Grid.Row="1" Grid.Column="0" Text="RL: —" FontSize="13" Margin="0,1"
                                   Foreground="#FF89B4FA"/>
                        <TextBlock x:Name="TxtSlipRR" Grid.Row="1" Grid.Column="1" Text="RR: —" FontSize="13" Margin="0,1"
                                   Foreground="#FFB4BEFE"/>
                    </Grid>
                </Grid>
            </Border>
        </Grid>
    </Border>
</UserControl>
```

---

### LiveDataPanel.xaml.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\LiveDataPanel.xaml.cs`

```
using System.Windows.Controls;
using System.Windows.Media;
using ForzaMonitor.Helpers;
using ForzaMonitor.Models;
using ForzaMonitor.Services;

namespace ForzaMonitor.Controls
{
    public partial class LiveDataPanel : UserControl
    {
        private TelemetryDataStore? _dataStore;
        private readonly SolidColorBrush _slipNormalBrush = new(Color.FromRgb(0x89, 0xDC, 0xEB));
        private readonly SolidColorBrush _slipHighBrush = new(Color.FromRgb(0xF3, 0x8B, 0xA8));

        public LiveDataPanel()
        {
            InitializeComponent();
        }

        public void Initialize(TelemetryDataStore dataStore)
        {
            _dataStore = dataStore;
        }

        public void Update()
        {
            if (_dataStore == null) return;

            var snap = _dataStore.GetLatest();
            if (snap == null)
            {
                ClearDisplay();
                return;
            }

            TxtLap.Text = $"Lap {snap.LapNumber + 1}";
            TxtLapTime.Text = TimeFormatHelper.FormatTime(snap.CurrentLap);
            TxtSpeed.Text = snap.SpeedKmh.ToString("F1");
            TxtPower.Text = snap.PowerHP.ToString("F0");

            TxtHorizG.Text = snap.HorizontalAcceleration.ToString("F2");
            TxtVertG.Text = snap.AccelerationY.ToString("F2");

            // Throttle/Brake bars updated via ScaleTransform
            // Accel and Brake are already 0-1 floats from parser
            ThrottleScale.ScaleX = Math.Clamp(snap.Accel, 0, 1);
            BrakeScale.ScaleX = Math.Clamp(snap.Brake, 0, 1);

            // Slip values with color
            UpdateSlipText(TxtSlipFL, "FL", snap.TireCombinedSlipFrontLeft);
            UpdateSlipText(TxtSlipFR, "FR", snap.TireCombinedSlipFrontRight);
            UpdateSlipText(TxtSlipRL, "RL", snap.TireCombinedSlipRearLeft);
            UpdateSlipText(TxtSlipRR, "RR", snap.TireCombinedSlipRearRight);
        }

        private void UpdateSlipText(System.Windows.Controls.TextBlock tb, string label, float value)
        {
            tb.Text = $"{label}: {value:F3}";
            tb.Foreground = value > 1.0f ? _slipHighBrush : _slipNormalBrush;
        }

        private void ClearDisplay()
        {
            TxtLap.Text = "—";
            TxtLapTime.Text = "—";
            TxtSpeed.Text = "—";
            TxtPower.Text = "—";
            TxtHorizG.Text = "—";
            TxtVertG.Text = "—";
            TxtSlipFL.Text = "FL: —";
            TxtSlipFR.Text = "FR: —";
            TxtSlipRL.Text = "RL: —";
            TxtSlipRR.Text = "RR: —";
            ThrottleScale.ScaleX = 0;
            BrakeScale.ScaleX = 0;
        }
    }
}
```

---

### NoScrollWheelScrollViewer.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Controls\NoScrollWheelScrollViewer.cs`

```
using System.Windows;
using System.Windows.Controls;
using System.Windows.Input;
using System.Windows.Media;

namespace ForzaMonitor.Controls
{
    public class NoScrollWheelScrollViewer : ScrollViewer
    {
        protected override void OnMouseWheel(MouseWheelEventArgs e)
        {
            if (e.Handled) return;

            // Walk up visual tree to see if a ChartControl is under the mouse
            var element = e.OriginalSource as DependencyObject;
            while (element != null)
            {
                if (element is ChartControl)
                {
                    // Don't scroll - let the chart handle zoom
                    return;
                }
                element = VisualTreeHelper.GetParent(element);
            }

            // No chart found under mouse - do normal scroll
            base.OnMouseWheel(e);
        }
    }
}
```

---

### SegmentColorHelper.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Helpers\SegmentColorHelper.cs`

```
using ForzaMonitor.Models;
using SkiaSharp;

namespace ForzaMonitor.Helpers
{
    /// <summary>
    /// Resolves which color to draw for a given value based on a sorted segment list.
    /// </summary>
    public static class SegmentColorHelper
    {
        /// <summary>
        /// Returns the color whose Threshold is the largest value â‰¤ <paramref name="value"/>.
        /// Falls back to <paramref name="fallback"/> when no segment qualifies.
        /// <para>Segments must be sorted ascending by Threshold.</para>
        /// </summary>
        public static SKColor GetColor(
            float value,
            IReadOnlyList<SegmentColorEntry>? segments,
            SKColor fallback)
        {
            if (segments == null || segments.Count == 0)
                return fallback;

            SKColor result = fallback;
            foreach (var seg in segments)          // list is sorted ascending
            {
                if (value >= seg.Threshold)
                    result = seg.Color;
                else
                    break;
            }
            return result;
        }

        /// <summary>
        /// Convenience overload that accepts a mutable list.
        /// </summary>
        public static SKColor GetColor(
            float value,
            List<SegmentColorEntry>? segments,
            SKColor fallback)
            => GetColor(value, (IReadOnlyList<SegmentColorEntry>?)segments, fallback);
    }
}

```

---

### SkColorJsonConverter.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Helpers\SkColorJsonConverter.cs`

```
using Newtonsoft.Json;
using SkiaSharp;

namespace ForzaMonitor.Helpers
{
    public class SKColorJsonConverter : JsonConverter<SKColor>
    {
        public override SKColor ReadJson(JsonReader reader, Type objectType, SKColor existingValue,
            bool hasExistingValue, JsonSerializer serializer)
        {
            var str = reader.Value?.ToString();
            if (string.IsNullOrEmpty(str))
                return SKColors.White;

            str = str.TrimStart('#');
            try
            {
                if (str.Length == 6)
                {
                    byte r = Convert.ToByte(str.Substring(0, 2), 16);
                    byte g = Convert.ToByte(str.Substring(2, 2), 16);
                    byte b = Convert.ToByte(str.Substring(4, 2), 16);
                    return new SKColor(r, g, b);
                }
                if (str.Length == 8)
                {
                    byte a = Convert.ToByte(str.Substring(0, 2), 16);
                    byte r = Convert.ToByte(str.Substring(2, 2), 16);
                    byte g = Convert.ToByte(str.Substring(4, 2), 16);
                    byte b = Convert.ToByte(str.Substring(6, 2), 16);
                    return new SKColor(r, g, b, a);
                }
            }
            catch { }
            return SKColors.White;
        }

        public override void WriteJson(JsonWriter writer, SKColor value, JsonSerializer serializer)
        {
            writer.WriteValue($"#{value.Red:X2}{value.Green:X2}{value.Blue:X2}");
        }
    }
}
```

---

### SkiaFontHelper.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Helpers\SkiaFontHelper.cs`

```
using SkiaSharp;

namespace ForzaMonitor.Helpers
{
    /// <summary>
    /// Helper to ensure proper Chinese font rendering in SkiaSharp
    /// </summary>
    public static class SkiaFontHelper
    {
        private static SKTypeface? _cachedTypeface;

        public static SKTypeface GetChineseTypeface()
        {
            if (_cachedTypeface != null) return _cachedTypeface;

            // Try loading Chinese fonts in order of preference
            string[] fontNames = new[]
            {
                "Microsoft YaHei UI",
                "Microsoft YaHei",
                "SimHei",
                "微软雅黑",
                "PingFang SC",
                "Noto Sans CJK SC",
                "Source Han Sans SC"
            };

            foreach (var name in fontNames)
            {
                var typeface = SKTypeface.FromFamilyName(name);
                if (typeface != null && typeface.FamilyName != "")
                {
                    _cachedTypeface = typeface;
                    return typeface;
                }
            }

            // Fallback to default
            _cachedTypeface = SKTypeface.Default;
            return _cachedTypeface;
        }

        public static SKPaint CreateTextPaint(float textSize, SKColor color, bool bold = false)
        {
            return new SKPaint
            {
                Color = color,
                TextSize = textSize,
                IsAntialias = true,
                Typeface = GetChineseTypeface(),
                FakeBoldText = bold,
                SubpixelText = true,
                LcdRenderText = true
            };
        }
    }
}
```

---

### TimeFormatHelper.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Helpers\TimeFormatHelper.cs`

```
namespace ForzaMonitor.Helpers
{
    public static class TimeFormatHelper
    {
        public static string FormatTime(double totalSeconds)
        {
            if (double.IsNaN(totalSeconds) || double.IsInfinity(totalSeconds))
                return "00:00:000";

            bool negative = totalSeconds < 0;
            totalSeconds = Math.Abs(totalSeconds);

            int minutes = (int)(totalSeconds / 60);
            double remainder = totalSeconds - minutes * 60;
            int seconds = (int)remainder;
            int milliseconds = (int)((remainder - seconds) * 1000);

            string prefix = negative ? "-" : "";
            return $"{prefix}{minutes:D2}:{seconds:D2}:{milliseconds:D3}";
        }

        public static string FormatLapTime(ushort lapNumber, float currentLapSeconds)
        {
            if (currentLapSeconds < 0) currentLapSeconds = 0;
            return $"Lap {lapNumber + 1}: {FormatTime(currentLapSeconds)}";
        }

        public static string FormatTimestamp(double relativeSeconds)
        {
            return FormatTime(relativeSeconds);
        }

        public static double GetNiceTickInterval(double range, int maxTicks)
        {
            if (range <= 0 || maxTicks <= 0) return 1;

            double roughInterval = range / maxTicks;

            if (roughInterval <= 0) return 1;

            double exponent = Math.Floor(Math.Log10(roughInterval));
            double fraction = roughInterval / Math.Pow(10, exponent);

            double niceFraction;
            if (fraction <= 1.0) niceFraction = 1.0;
            else if (fraction <= 2.0) niceFraction = 2.0;
            else if (fraction <= 2.5) niceFraction = 2.5;
            else if (fraction <= 5.0) niceFraction = 5.0;
            else niceFraction = 10.0;

            double result = niceFraction * Math.Pow(10, exponent);
            return Math.Max(result, 1e-10); // Prevent zero
        }

        public static double GetNiceTimeTickInterval(double rangeSec, int maxTicks)
        {
            if (rangeSec <= 0 || maxTicks <= 0) return 1;

            double roughInterval = rangeSec / maxTicks;

            double[] niceIntervals =
            {
                0.01, 0.02, 0.05,
                0.1, 0.2, 0.5,
                1, 2, 5,
                10, 15, 30,
                60, 120, 300,
                600, 1200, 3600
            };

            foreach (var interval in niceIntervals)
            {
                if (interval >= roughInterval)
                    return interval;
            }

            return niceIntervals[^1];
        }
    }
}
```

---

### UnitConverter.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Helpers\UnitConverter.cs`

```
namespace ForzaMonitor.Helpers
{
    /// <summary>
    /// Static unit conversion helpers used throughout the application.
    /// </summary>
    public static class UnitConverter
    {
        // ── Speed ──────────────────────────────────────────────────────────
        public static float MpsToKmh(float mps)  => mps * 3.6f;
        public static float MpsToMph(float mps)  => mps * 2.23694f;

        // ── Temperature ────────────────────────────────────────────────────
        /// <summary>Fahrenheit → Celsius</summary>
        public static float FToC(float f) => (f - 32f) * 5f / 9f;

        // ── Power ──────────────────────────────────────────────────────────
        public static float WattsToKw(float w)  => w / 1000f;
        public static float WattsToHp(float w)  => w / 745.699f;

        // ── Torque ─────────────────────────────────────────────────────────
        public static float NmToLbFt(float nm)  => nm * 0.737562f;

        // ── Acceleration ───────────────────────────────────────────────────
        /// <summary>m/s² → G  (1 G ≈ 9.80665 m/s²)</summary>
        public static float Mps2ToG(float mps2) => mps2 / 9.80665f;

        // ── Controls (raw game bytes → display %) ─────────────────────────
        /// <summary>0–255 byte → 0–100 %</summary>
        public static float ByteToPercent(byte b) => b / 255f * 100f;

        /// <summary>-128…127 signed byte → -100…~99.2 %</summary>
        public static float SteerToPercent(sbyte s) => s / 128f * 100f;

        // ── Y-range rescaling (e.g. m/s² default range → G default range) ─
        /// <summary>
        /// Rescale a Y boundary value by the same factor as ConvertAccel.
        /// Useful so default chart ranges stay consistent after unit switch.
        /// </summary>
        public static float RescaleForG(float rangeValue) => rangeValue / 9.80665f;

        public static float RescaleForKmhToMph(float kmh)  => kmh * 0.621371f;
        public static float RescaleForKwToHp(float kw)     => kw * 1.34102f;
        public static float RescaleForNmToLbFt(float nm)   => nm * 0.737562f;

        /// <summary>Convert a Celsius threshold to Fahrenheit (for range/segment rescaling).</summary>
        public static float CToF(float c) => c * 9f / 5f + 32f;
    }
}

```

---

### ChartConfiguration.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Models\ChartConfiguration.cs`

```
using Newtonsoft.Json;
using SkiaSharp;
using ForzaMonitor.Helpers;

namespace ForzaMonitor.Models
{
    // =========================================================================
    // DataSeriesConfig  –  one series within a chart
    // =========================================================================
    public class DataSeriesConfig
    {
        public ChartDataType DataType { get; set; }

        [JsonConverter(typeof(SKColorJsonConverter))]
        public SKColor Color { get; set; }

        // Y range (in display units, i.e. after unit conversion)
        public double YMin { get; set; }
        public double YMax { get; set; }

        public bool Visible { get; set; } = true;

        // ── Unit conversion ───────────────────────────────────────────────
        /// <summary>
        /// When true, display the alternative unit (mph / HP / G / °F / lb-ft).
        /// Only meaningful for types where ChartDataTypeHelper.HasAltUnit() returns true.
        /// </summary>
        public bool UseAltUnit { get; set; } = false;

        // ── Segment colours ───────────────────────────────────────────────
        /// <summary>
        /// Custom segment-colour list (sorted ascending by Threshold, in display units).
        /// Null / empty → use ChartDataTypeHelper.GetDefaultSegmentColors().
        /// </summary>
        public List<SegmentColorEntry>? SegmentColors { get; set; } = null;

        /// <summary>
        /// Set to true to completely suppress segment colouring and use only Color.
        /// Useful even when GetDefaultSegmentColors() would return a non-null list.
        /// </summary>
        public bool DisableSegmentColors { get; set; } = false;

        // ── Constructors ──────────────────────────────────────────────────
        public DataSeriesConfig() { }

        public DataSeriesConfig(ChartDataType dataType)
        {
            DataType = dataType;
            Color    = ChartDataTypeHelper.GetDefaultColor(dataType);
            var (min, max) = ChartDataTypeHelper.GetDefaultRange(dataType, false);
            YMin = min;
            YMax = max;
        }

        // ─── Effective segment colours (resolves default vs. custom) ──────
        [JsonIgnore]
        public List<SegmentColorEntry>? EffectiveSegmentColors
        {
            get
            {
                if (DisableSegmentColors) return null;
                if (SegmentColors != null && SegmentColors.Count > 0) return SegmentColors;
                return ChartDataTypeHelper.GetDefaultSegmentColors(DataType);
            }
        }

        // ─── Clone ────────────────────────────────────────────────────────
        public DataSeriesConfig Clone()
        {
            var c = new DataSeriesConfig
            {
                DataType             = DataType,
                Color                = Color,
                YMin                 = YMin,
                YMax                 = YMax,
                Visible              = Visible,
                UseAltUnit           = UseAltUnit,
                DisableSegmentColors = DisableSegmentColors,
            };

            if (SegmentColors != null)
                c.SegmentColors = SegmentColors.Select(s => s.Clone()).ToList();

            return c;
        }
    }

    // =========================================================================
    // ChartConfiguration  –  one chart panel
    // =========================================================================
    public class ChartConfiguration
    {
        public string Id    { get; set; } = Guid.NewGuid().ToString();
        public string Title { get; set; } = "";

        public List<DataSeriesConfig> DataSeries { get; set; } = new();

        // ── View state ────────────────────────────────────────────────────
        public double ViewXMin { get; set; } = 0;
        public double ViewXMax { get; set; } = 30;

        [JsonIgnore]
        public bool AutoScrollX { get; set; } = true;

        // ── Display options ───────────────────────────────────────────────
        public bool ConnectPoints { get; set; } = false;

        // X-axis row visibility
        public bool ShowLapTime   { get; set; } = true;   // row 1: "Lap N: mm:ss:ms"
        public bool ShowTimestamp { get; set; } = true;   // row 2: system timestamp
        public bool ShowRaceTime  { get; set; } = false;  // row 3: race total time

        // ── Highlight current global time ─────────────────────────────────
        public bool HighlightCurrentTime { get; set; } = false;

        // ── Computed ──────────────────────────────────────────────────────
        [JsonIgnore]
        public bool IsMerged => DataSeries.Count > 1;

        // ── Clone ─────────────────────────────────────────────────────────
        public ChartConfiguration Clone()
        {
            var c = new ChartConfiguration
            {
                Id                   = Guid.NewGuid().ToString(),
                Title                = Title,
                ViewXMin             = ViewXMin,
                ViewXMax             = ViewXMax,
                AutoScrollX          = AutoScrollX,
                ConnectPoints        = ConnectPoints,
                ShowLapTime          = ShowLapTime,
                ShowTimestamp        = ShowTimestamp,
                ShowRaceTime         = ShowRaceTime,
                HighlightCurrentTime = HighlightCurrentTime,
            };
            foreach (var s in DataSeries) c.DataSeries.Add(s.Clone());
            return c;
        }
    }
}

```

---

### ChartDataType.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Models\ChartDataType.cs`

```
using ForzaMonitor.Helpers;
using SkiaSharp;

namespace ForzaMonitor.Models
{
    // =========================================================================
    // Enum  –  explicit integer values for JSON/save-file stability
    // =========================================================================
    public enum ChartDataType
    {
        // ── Acceleration ──────────────────────────────────────────────────
        HorizontalAcceleration   =  0,  // √(X²+Z²),  m/s²  or  G
        VerticalAcceleration     =  1,  // Y,          m/s²  or  G  (signed)

        // ── Tire: Combined Slip ───────────────────────────────────────────
        TireCombinedSlipFrontLeft  =  2,
        TireCombinedSlipFrontRight =  3,
        TireCombinedSlipRearLeft   =  4,
        TireCombinedSlipRearRight  =  5,

        // ── Speed / Power (legacy names kept for save-file compat) ────────
        Speed     =  6,   // km/h default,  mph alt
        Power     =  7,   // kW   default,  HP  alt

        // ── Controls (legacy names kept) ──────────────────────────────────
        Throttle  =  8,   // 0–100 %
        BrakeInput=  9,   // 0–100 %

        // ── Tire: Slip Ratio ──────────────────────────────────────────────
        TireSlipRatioFrontLeft  = 10,
        TireSlipRatioFrontRight = 11,
        TireSlipRatioRearLeft   = 12,
        TireSlipRatioRearRight  = 13,

        // ── Tire: Slip Angle ──────────────────────────────────────────────
        TireSlipAngleFrontLeft  = 14,
        TireSlipAngleFrontRight = 15,
        TireSlipAngleRearLeft   = 16,
        TireSlipAngleRearRight  = 17,

        // ── Tire: Temperature ─────────────────────────────────────────────
        TireTempFrontLeft  = 18,  // °C default,  °F alt
        TireTempFrontRight = 19,
        TireTempRearLeft   = 20,
        TireTempRearRight  = 21,

        // ── Tire: Wear  (FM8) ─────────────────────────────────────────────
        TireWearFrontLeft  = 22,  // 0–100 %
        TireWearFrontRight = 23,
        TireWearRearLeft   = 24,
        TireWearRearRight  = 25,

        // ── Suspension Travel ─────────────────────────────────────────────
        SuspensionFrontLeft  = 26,  // 0–100 %
        SuspensionFrontRight = 27,
        SuspensionRearLeft   = 28,
        SuspensionRearRight  = 29,

        // ── Engine ────────────────────────────────────────────────────────
        EngineRpm = 30,   // RPM
        Torque    = 31,   // N·m default,  lb-ft alt

        // ── Controls (new) ────────────────────────────────────────────────
        Clutch   = 32,   // 0–100 %
        HandBrake= 33,   // 0–100 %
        Gear     = 34,   // 0–8
        Steer    = 35,   // -100 … +100 %
        Fuel     = 36,   // 0–100 %
    }

    // =========================================================================
    // Static helper
    // =========================================================================
    public static class ChartDataTypeHelper
    {
        // ─── palette ──────────────────────────────────────────────────────
        private static readonly SKColor SkyBlue     = new(100, 180, 230);
        private static readonly SKColor SoftRed     = new(230, 100, 100);
        private static readonly SKColor WarmWhite   = new(240, 225, 200);
        private static readonly SKColor SoftOrange  = new(255, 170,  80);
        private static readonly SKColor OrangeRed   = new(235, 100,  40);
        private static readonly SKColor HardRed     = new(220,  50,  50);
        private static readonly SKColor OrangeYellow= new(255, 195,  40);

        // ─── GetDisplayName ───────────────────────────────────────────────
        public static string GetDisplayName(ChartDataType t) => t switch
        {
            ChartDataType.HorizontalAcceleration    => "水平加速度",
            ChartDataType.VerticalAcceleration      => "垂直加速度",
            ChartDataType.TireCombinedSlipFrontLeft => "综合滑移率-左前",
            ChartDataType.TireCombinedSlipFrontRight=> "综合滑移率-右前",
            ChartDataType.TireCombinedSlipRearLeft  => "综合滑移率-左后",
            ChartDataType.TireCombinedSlipRearRight => "综合滑移率-右后",
            ChartDataType.TireSlipRatioFrontLeft    => "滚动滑移率-左前",
            ChartDataType.TireSlipRatioFrontRight   => "滚动滑移率-右前",
            ChartDataType.TireSlipRatioRearLeft     => "滚动滑移率-左后",
            ChartDataType.TireSlipRatioRearRight    => "滚动滑移率-右后",
            ChartDataType.TireSlipAngleFrontLeft    => "纵向滑移角-左前",
            ChartDataType.TireSlipAngleFrontRight   => "纵向滑移角-右前",
            ChartDataType.TireSlipAngleRearLeft     => "纵向滑移角-左后",
            ChartDataType.TireSlipAngleRearRight    => "纵向滑移角-右后",
            ChartDataType.TireTempFrontLeft         => "轮胎温度-左前",
            ChartDataType.TireTempFrontRight        => "轮胎温度-右前",
            ChartDataType.TireTempRearLeft          => "轮胎温度-左后",
            ChartDataType.TireTempRearRight         => "轮胎温度-右后",
            ChartDataType.TireWearFrontLeft         => "轮胎磨损-左前",
            ChartDataType.TireWearFrontRight        => "轮胎磨损-右前",
            ChartDataType.TireWearRearLeft          => "轮胎磨损-左后",
            ChartDataType.TireWearRearRight         => "轮胎磨损-右后",
            ChartDataType.SuspensionFrontLeft       => "悬挂行程-左前",
            ChartDataType.SuspensionFrontRight      => "悬挂行程-右前",
            ChartDataType.SuspensionRearLeft        => "悬挂行程-左后",
            ChartDataType.SuspensionRearRight       => "悬挂行程-右后",
            ChartDataType.Speed                     => "速度",
            ChartDataType.Throttle                  => "油门",
            ChartDataType.BrakeInput                => "刹车",
            ChartDataType.Power                     => "功率",
            ChartDataType.EngineRpm                 => "转速",
            ChartDataType.Torque                    => "扭矩",
            ChartDataType.Clutch                    => "离合",
            ChartDataType.HandBrake                 => "手刹",
            ChartDataType.Gear                      => "档位",
            ChartDataType.Steer                     => "方向盘",
            ChartDataType.Fuel                      => "剩余燃油",
            _                                       => t.ToString()
        };

        // ─── GetShortName ─────────────────────────────────────────────────
        public static string GetShortName(ChartDataType t) => t switch
        {
            ChartDataType.HorizontalAcceleration    => "水平加速度",
            ChartDataType.VerticalAcceleration      => "垂直加速度",
            ChartDataType.TireCombinedSlipFrontLeft => "综合滑移FL",
            ChartDataType.TireCombinedSlipFrontRight=> "综合滑移FR",
            ChartDataType.TireCombinedSlipRearLeft  => "综合滑移RL",
            ChartDataType.TireCombinedSlipRearRight => "综合滑移RR",
            ChartDataType.TireSlipRatioFrontLeft    => "滚动滑移FL",
            ChartDataType.TireSlipRatioFrontRight   => "滚动滑移FR",
            ChartDataType.TireSlipRatioRearLeft     => "滚动滑移RL",
            ChartDataType.TireSlipRatioRearRight    => "滚动滑移RR",
            ChartDataType.TireSlipAngleFrontLeft    => "滑移角FL",
            ChartDataType.TireSlipAngleFrontRight   => "滑移角FR",
            ChartDataType.TireSlipAngleRearLeft     => "滑移角RL",
            ChartDataType.TireSlipAngleRearRight    => "滑移角RR",
            ChartDataType.TireTempFrontLeft         => "胎温FL",
            ChartDataType.TireTempFrontRight        => "胎温FR",
            ChartDataType.TireTempRearLeft          => "胎温RL",
            ChartDataType.TireTempRearRight         => "胎温RR",
            ChartDataType.TireWearFrontLeft         => "磨损FL",
            ChartDataType.TireWearFrontRight        => "磨损FR",
            ChartDataType.TireWearRearLeft          => "磨损RL",
            ChartDataType.TireWearRearRight         => "磨损RR",
            ChartDataType.SuspensionFrontLeft       => "悬挂FL",
            ChartDataType.SuspensionFrontRight      => "悬挂FR",
            ChartDataType.SuspensionRearLeft        => "悬挂RL",
            ChartDataType.SuspensionRearRight       => "悬挂RR",
            ChartDataType.Speed                     => "速度",
            ChartDataType.Throttle                  => "油门",
            ChartDataType.BrakeInput                => "刹车",
            ChartDataType.Power                     => "功率",
            ChartDataType.EngineRpm                 => "转速",
            ChartDataType.Torque                    => "扭矩",
            ChartDataType.Clutch                    => "离合",
            ChartDataType.HandBrake                 => "手刹",
            ChartDataType.Gear                      => "档位",
            ChartDataType.Steer                     => "方向盘",
            ChartDataType.Fuel                      => "燃油",
            _                                       => t.ToString()
        };

        // ─── GetUnitLabel ─────────────────────────────────────────────────
        /// <param name="useAlt">True = alternative unit (mph, HP, lb-ft, G, °F…)</param>
        public static string GetUnitLabel(ChartDataType t, bool useAlt) => t switch
        {
            ChartDataType.HorizontalAcceleration or
            ChartDataType.VerticalAcceleration   => useAlt ? "G"    : "m/s²",
            ChartDataType.Speed                  => useAlt ? "mph"  : "km/h",
            ChartDataType.Power                  => useAlt ? "HP"   : "kW",
            ChartDataType.Torque                 => useAlt ? "lb-ft": "N·m",
            ChartDataType.TireTempFrontLeft  or
            ChartDataType.TireTempFrontRight or
            ChartDataType.TireTempRearLeft   or
            ChartDataType.TireTempRearRight      => useAlt ? "°F"   : "°C",
            ChartDataType.TireWearFrontLeft  or
            ChartDataType.TireWearFrontRight or
            ChartDataType.TireWearRearLeft   or
            ChartDataType.TireWearRearRight      => "%",
            ChartDataType.SuspensionFrontLeft or
            ChartDataType.SuspensionFrontRight or
            ChartDataType.SuspensionRearLeft  or
            ChartDataType.SuspensionRearRight    => "%",
            ChartDataType.Throttle or
            ChartDataType.BrakeInput or
            ChartDataType.Clutch   or
            ChartDataType.HandBrake              => "%",
            ChartDataType.Fuel                   => "%",
            ChartDataType.Steer                  => "%",
            ChartDataType.EngineRpm              => "RPM",
            _ => ""
        };

        // ─── GetDefaultYRange ─────────────────────────────────────────────
        /// <returns>(min, max) in display units</returns>
        public static (double min, double max) GetDefaultRange(ChartDataType t, bool useAlt = false)
        {
            // raw (default-unit) ranges
            (double min, double max) r = t switch
            {
                ChartDataType.HorizontalAcceleration  => (  0,  30),
                ChartDataType.VerticalAcceleration    => (-10,  20),
                ChartDataType.TireCombinedSlipFrontLeft or
                ChartDataType.TireCombinedSlipFrontRight or
                ChartDataType.TireCombinedSlipRearLeft  or
                ChartDataType.TireCombinedSlipRearRight => ( 0, 1.5),
                ChartDataType.TireSlipRatioFrontLeft or
                ChartDataType.TireSlipRatioFrontRight or
                ChartDataType.TireSlipRatioRearLeft  or
                ChartDataType.TireSlipRatioRearRight => (  0, 1.5),
                ChartDataType.TireSlipAngleFrontLeft or
                ChartDataType.TireSlipAngleFrontRight or
                ChartDataType.TireSlipAngleRearLeft  or
                ChartDataType.TireSlipAngleRearRight => (  0, 1.5),
                ChartDataType.TireTempFrontLeft or
                ChartDataType.TireTempFrontRight or
                ChartDataType.TireTempRearLeft  or
                ChartDataType.TireTempRearRight   => ( 70, 150),          // °C
                ChartDataType.TireWearFrontLeft  or
                ChartDataType.TireWearFrontRight or
                ChartDataType.TireWearRearLeft   or
                ChartDataType.TireWearRearRight  => (  0, 100),           // %
                ChartDataType.SuspensionFrontLeft or
                ChartDataType.SuspensionFrontRight or
                ChartDataType.SuspensionRearLeft  or
                ChartDataType.SuspensionRearRight => (  0, 100),          // %
                ChartDataType.Speed     => (  0, 300),                    // km/h
                ChartDataType.Throttle  => (  0, 100),
                ChartDataType.BrakeInput=> (  0, 100),
                ChartDataType.Power     => (  0, 500),                    // kW
                ChartDataType.EngineRpm => (  0, 10000),
                ChartDataType.Torque    => (  0, 800),                    // N·m
                ChartDataType.Clutch    => (  0, 100),
                ChartDataType.HandBrake => (  0, 100),
                ChartDataType.Gear      => (  0,   8),
                ChartDataType.Steer     => (-100, 100),
                ChartDataType.Fuel      => (  0, 100),
                _                       => (  0,   1)
            };

            if (!useAlt) return r;

            // rescale to alt unit
            return t switch
            {
                ChartDataType.HorizontalAcceleration or
                ChartDataType.VerticalAcceleration
                    => (UnitConverter.RescaleForG((float)r.min),
                        UnitConverter.RescaleForG((float)r.max)),
                ChartDataType.Speed
                    => (UnitConverter.RescaleForKmhToMph((float)r.min),
                        UnitConverter.RescaleForKmhToMph((float)r.max)),
                ChartDataType.Power
                    => (UnitConverter.RescaleForKwToHp((float)r.min),
                        UnitConverter.RescaleForKwToHp((float)r.max)),
                ChartDataType.Torque
                    => (UnitConverter.RescaleForNmToLbFt((float)r.min),
                        UnitConverter.RescaleForNmToLbFt((float)r.max)),
                ChartDataType.TireTempFrontLeft or
                ChartDataType.TireTempFrontRight or
                ChartDataType.TireTempRearLeft  or
                ChartDataType.TireTempRearRight
                    => (UnitConverter.CToF((float)r.min),
                        UnitConverter.CToF((float)r.max)),
                _ => r
            };
        }

        // ─── Backward-compat overload ─────────────────────────────────────
        public static (double min, double max) GetDefaultRange(ChartDataType t)
            => GetDefaultRange(t, false);

        // ─── GetDefaultColor ──────────────────────────────────────────────
        public static SKColor GetDefaultColor(ChartDataType t) => t switch
        {
            ChartDataType.HorizontalAcceleration    => new SKColor(0xFF, 0xB8, 0x6C),
            ChartDataType.VerticalAcceleration      => new SKColor(0xA6, 0xE3, 0xA1),
            ChartDataType.TireCombinedSlipFrontLeft or
            ChartDataType.TireSlipRatioFrontLeft    or
            ChartDataType.TireSlipAngleFrontLeft    => new SKColor(0x89, 0xDC, 0xEB),
            ChartDataType.TireCombinedSlipFrontRight or
            ChartDataType.TireSlipRatioFrontRight   or
            ChartDataType.TireSlipAngleFrontRight   => new SKColor(0x74, 0xC7, 0xEC),
            ChartDataType.TireCombinedSlipRearLeft  or
            ChartDataType.TireSlipRatioRearLeft     or
            ChartDataType.TireSlipAngleRearLeft     => new SKColor(0x89, 0xB4, 0xFA),
            ChartDataType.TireCombinedSlipRearRight or
            ChartDataType.TireSlipRatioRearRight    or
            ChartDataType.TireSlipAngleRearRight    => new SKColor(0xB4, 0xBE, 0xFE),
            ChartDataType.TireTempFrontLeft  or
            ChartDataType.TireWearFrontLeft  or
            ChartDataType.SuspensionFrontLeft        => SkyBlue,
            ChartDataType.TireTempFrontRight or
            ChartDataType.TireWearFrontRight or
            ChartDataType.SuspensionFrontRight       => new SKColor( 80, 160, 210),
            ChartDataType.TireTempRearLeft   or
            ChartDataType.TireWearRearLeft   or
            ChartDataType.SuspensionRearLeft         => new SKColor(100, 140, 200),
            ChartDataType.TireTempRearRight  or
            ChartDataType.TireWearRearRight  or
            ChartDataType.SuspensionRearRight        => new SKColor(130, 120, 190),
            ChartDataType.Speed                      => new SKColor(0xF5, 0xC2, 0xE7),
            ChartDataType.Throttle                   => new SKColor(0xA6, 0xE3, 0xA1),
            ChartDataType.BrakeInput                 => new SKColor(0xF3, 0x8B, 0xA8),
            ChartDataType.Power                      => new SKColor(0xCB, 0xA6, 0xF7),
            ChartDataType.EngineRpm                  => new SKColor(0xFA, 0xB3, 0x87),
            ChartDataType.Torque                     => new SKColor(0xF9, 0xE2, 0xAF),
            ChartDataType.Clutch                     => new SKColor(0xA6, 0xE3, 0xA1),
            ChartDataType.HandBrake                  => new SKColor(0xF3, 0x8B, 0xA8),
            ChartDataType.Gear                       => new SKColor(0xCD, 0xD6, 0xF4),
            ChartDataType.Steer                      => new SKColor(0x89, 0xB4, 0xFA),
            ChartDataType.Fuel                       => new SKColor(0x94, 0xE2, 0xD5),
            _                                        => new SKColor(0xCD, 0xD6, 0xF4)
        };

        // ─── GetDefaultSegmentColors ──────────────────────────────────────
        /// <summary>
        /// Returns the built-in segment-color list for types that have one,
        /// or null for plain-colour types.
        /// Values are in the DEFAULT (non-alt) display unit.
        /// </summary>
        public static List<SegmentColorEntry>? GetDefaultSegmentColors(ChartDataType t)
        {
            switch (t)
            {
                // Slip types  (threshold in raw slip units)
                case ChartDataType.TireCombinedSlipFrontLeft:
                case ChartDataType.TireCombinedSlipFrontRight:
                case ChartDataType.TireCombinedSlipRearLeft:
                case ChartDataType.TireCombinedSlipRearRight:
                case ChartDataType.TireSlipRatioFrontLeft:
                case ChartDataType.TireSlipRatioFrontRight:
                case ChartDataType.TireSlipRatioRearLeft:
                case ChartDataType.TireSlipRatioRearRight:
                case ChartDataType.TireSlipAngleFrontLeft:
                case ChartDataType.TireSlipAngleFrontRight:
                case ChartDataType.TireSlipAngleRearLeft:
                case ChartDataType.TireSlipAngleRearRight:
                    return new List<SegmentColorEntry>
                    {
                        new(0f,   SkyBlue),   // ≤ 1: 淡蓝
                        new(1f,   SoftRed),   // > 1: 淡红
                    };

                // Tire temp (°C)
                case ChartDataType.TireTempFrontLeft:
                case ChartDataType.TireTempFrontRight:
                case ChartDataType.TireTempRearLeft:
                case ChartDataType.TireTempRearRight:
                    return new List<SegmentColorEntry>
                    {
                        new(  0f,  SkyBlue),     // < 80°C
                        new( 80f,  WarmWhite),   // 80–115°C
                        new(115f,  SoftOrange),  // 115–135°C
                        new(135f,  OrangeRed),   // 135–150°C
                        new(150f,  HardRed),     // > 150°C
                    };

                // Tire wear (%)
                case ChartDataType.TireWearFrontLeft:
                case ChartDataType.TireWearFrontRight:
                case ChartDataType.TireWearRearLeft:
                case ChartDataType.TireWearRearRight:
                    return new List<SegmentColorEntry>
                    {
                        new(  0f,  SkyBlue),      // 0–50 %
                        new( 50f,  OrangeYellow), // 50–60 %
                        new( 60f,  OrangeRed),    // 60–80 %
                        new( 80f,  HardRed),      // > 80 %
                    };

                // Suspension (%)
                case ChartDataType.SuspensionFrontLeft:
                case ChartDataType.SuspensionFrontRight:
                case ChartDataType.SuspensionRearLeft:
                case ChartDataType.SuspensionRearRight:
                    return new List<SegmentColorEntry>
                    {
                        new(  0f,  SoftRed),   // < 10 %
                        new( 10f,  SkyBlue),   // 10–90 %
                        new( 90f,  SoftRed),   // > 90 %
                    };

                default:
                    return null;  // use solid GetDefaultColor
            }
        }

        // ─── HasAltUnit ───────────────────────────────────────────────────
        public static bool HasAltUnit(ChartDataType t) => t switch
        {
            ChartDataType.HorizontalAcceleration or
            ChartDataType.VerticalAcceleration   => true,   // G
            ChartDataType.Speed                  => true,   // mph
            ChartDataType.Power                  => true,   // HP
            ChartDataType.Torque                 => true,   // lb-ft
            ChartDataType.TireTempFrontLeft  or
            ChartDataType.TireTempFrontRight or
            ChartDataType.TireTempRearLeft   or
            ChartDataType.TireTempRearRight      => true,   // °F
            _                                    => false
        };

        // ─── IsSlipType ───────────────────────────────────────────────────
        public static bool IsSlipType(ChartDataType t) =>
            t >= ChartDataType.TireCombinedSlipFrontLeft &&
            t <= ChartDataType.TireSlipAngleRearRight;

        // ─── GetValue  (main query from rendering layer) ──────────────────
        /// <summary>
        /// Returns the display-unit value for <paramref name="t"/> from snapshot.
        /// <para>useAlt: if true returns alternative unit (mph / HP / G / °F…)</para>
        /// </summary>
        public static float GetValue(TelemetrySnapshot s, ChartDataType t, bool useAlt = false)
        {
            switch (t)
            {
                // ── Acceleration ──────────────────────────────────────────
                case ChartDataType.HorizontalAcceleration:
                    return useAlt
                        ? UnitConverter.Mps2ToG(s.HorizontalAcceleration)
                        : s.HorizontalAcceleration;

                case ChartDataType.VerticalAcceleration:
                    return useAlt
                        ? UnitConverter.Mps2ToG(s.AccelerationY)
                        : s.AccelerationY;

                // ── Tire: Combined Slip ────────────────────────────────────
                case ChartDataType.TireCombinedSlipFrontLeft:  return s.TireCombinedSlipFrontLeft;
                case ChartDataType.TireCombinedSlipFrontRight: return s.TireCombinedSlipFrontRight;
                case ChartDataType.TireCombinedSlipRearLeft:   return s.TireCombinedSlipRearLeft;
                case ChartDataType.TireCombinedSlipRearRight:  return s.TireCombinedSlipRearRight;

                // ── Tire: Slip Ratio ───────────────────────────────────────
                case ChartDataType.TireSlipRatioFrontLeft:  return s.TireSlipRatioFrontLeft;
                case ChartDataType.TireSlipRatioFrontRight: return s.TireSlipRatioFrontRight;
                case ChartDataType.TireSlipRatioRearLeft:   return s.TireSlipRatioRearLeft;
                case ChartDataType.TireSlipRatioRearRight:  return s.TireSlipRatioRearRight;

                // ── Tire: Slip Angle ───────────────────────────────────────
                case ChartDataType.TireSlipAngleFrontLeft:  return s.TireSlipAngleFrontLeft;
                case ChartDataType.TireSlipAngleFrontRight: return s.TireSlipAngleFrontRight;
                case ChartDataType.TireSlipAngleRearLeft:   return s.TireSlipAngleRearLeft;
                case ChartDataType.TireSlipAngleRearRight:  return s.TireSlipAngleRearRight;

                // ── Tire: Temperature  (raw = °F; default display = °C) ────
                case ChartDataType.TireTempFrontLeft:
                    return useAlt ? s.TireTempFrontLeft  : UnitConverter.FToC(s.TireTempFrontLeft);
                case ChartDataType.TireTempFrontRight:
                    return useAlt ? s.TireTempFrontRight : UnitConverter.FToC(s.TireTempFrontRight);
                case ChartDataType.TireTempRearLeft:
                    return useAlt ? s.TireTempRearLeft   : UnitConverter.FToC(s.TireTempRearLeft);
                case ChartDataType.TireTempRearRight:
                    return useAlt ? s.TireTempRearRight  : UnitConverter.FToC(s.TireTempRearRight);

                // ── Tire: Wear  (0-1 raw → 0-100 %) ───────────────────────
                case ChartDataType.TireWearFrontLeft:  return s.TireWearFrontLeft  * 100f;
                case ChartDataType.TireWearFrontRight: return s.TireWearFrontRight * 100f;
                case ChartDataType.TireWearRearLeft:   return s.TireWearRearLeft   * 100f;
                case ChartDataType.TireWearRearRight:  return s.TireWearRearRight  * 100f;

                // ── Suspension  (0-1 raw → 0-100 %) ───────────────────────
                case ChartDataType.SuspensionFrontLeft:  return s.SuspensionFrontLeft  * 100f;
                case ChartDataType.SuspensionFrontRight: return s.SuspensionFrontRight * 100f;
                case ChartDataType.SuspensionRearLeft:   return s.SuspensionRearLeft   * 100f;
                case ChartDataType.SuspensionRearRight:  return s.SuspensionRearRight  * 100f;

                // ── Speed ──────────────────────────────────────────────────
                case ChartDataType.Speed:
                    return useAlt
                        ? UnitConverter.MpsToMph(s.Speed)
                        : UnitConverter.MpsToKmh(s.Speed);

                // ── Controls: Throttle / Brake / Clutch / HandBrake ───────
                case ChartDataType.Throttle:
                    return s.AccelRaw > 0 ? s.AccelRaw / 255f * 100f : s.Accel * 100f;
                case ChartDataType.BrakeInput:
                    return s.BrakeRaw > 0 ? s.BrakeRaw / 255f * 100f : s.Brake * 100f;
                case ChartDataType.Clutch:    return s.ClutchRaw    / 255f * 100f;
                case ChartDataType.HandBrake: return s.HandBrakeRaw / 255f * 100f;

                // ── Steer  (-128…127 → -100…100 %) ───────────────────────
                case ChartDataType.Steer: return UnitConverter.SteerToPercent(s.SteerRaw);

                // ── Gear ──────────────────────────────────────────────────
                case ChartDataType.Gear: return s.GearRaw;

                // ── Power  (kW default, HP alt) ────────────────────────────
                case ChartDataType.Power:
                    return useAlt
                        ? UnitConverter.WattsToHp(s.Power)
                        : UnitConverter.WattsToKw(s.Power);

                // ── Engine RPM ────────────────────────────────────────────
                case ChartDataType.EngineRpm: return s.CurrentEngineRpm;

                // ── Torque  (N·m default, lb-ft alt) ─────────────────────
                case ChartDataType.Torque:
                    return useAlt ? UnitConverter.NmToLbFt(s.Torque) : s.Torque;

                // ── Fuel  (0-1 raw → 0-100 %) ─────────────────────────────
                case ChartDataType.Fuel: return s.Fuel * 100f;

                default: return 0f;
            }
        }

        // ─── Preset groups for NewChartDialog ─────────────────────────────
        public static readonly Dictionary<string, ChartDataType[]> Presets = new()
        {
            ["全选"] = (ChartDataType[])Enum.GetValues(typeof(ChartDataType)),

            ["轮胎滑移"] = new[]
            {
                ChartDataType.TireCombinedSlipFrontLeft,  ChartDataType.TireCombinedSlipFrontRight,
                ChartDataType.TireCombinedSlipRearLeft,   ChartDataType.TireCombinedSlipRearRight,
                ChartDataType.TireSlipRatioFrontLeft,     ChartDataType.TireSlipRatioFrontRight,
                ChartDataType.TireSlipRatioRearLeft,      ChartDataType.TireSlipRatioRearRight,
                ChartDataType.TireSlipAngleFrontLeft,     ChartDataType.TireSlipAngleFrontRight,
                ChartDataType.TireSlipAngleRearLeft,      ChartDataType.TireSlipAngleRearRight,
            },

            ["轮胎状态"] = new[]
            {
                ChartDataType.TireTempFrontLeft,  ChartDataType.TireTempFrontRight,
                ChartDataType.TireTempRearLeft,   ChartDataType.TireTempRearRight,
                ChartDataType.TireWearFrontLeft,  ChartDataType.TireWearFrontRight,
                ChartDataType.TireWearRearLeft,   ChartDataType.TireWearRearRight,
            },

            ["悬挂"] = new[]
            {
                ChartDataType.SuspensionFrontLeft,  ChartDataType.SuspensionFrontRight,
                ChartDataType.SuspensionRearLeft,   ChartDataType.SuspensionRearRight,
            },

            ["车辆控制"] = new[]
            {
                ChartDataType.Throttle, ChartDataType.BrakeInput,
                ChartDataType.Clutch,   ChartDataType.HandBrake,
                ChartDataType.Gear,     ChartDataType.Steer,
            },

            ["动力系统"] = new[]
            {
                ChartDataType.Speed, ChartDataType.EngineRpm,
                ChartDataType.Power, ChartDataType.Torque, ChartDataType.Fuel,
            },

            ["加速度"] = new[]
            {
                ChartDataType.HorizontalAcceleration,
                ChartDataType.VerticalAcceleration,
            },
        };
    }
}

```

---

### SegmentColorEntry.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Models\SegmentColorEntry.cs`

```
using Newtonsoft.Json;
using SkiaSharp;
using ForzaMonitor.Helpers;

namespace ForzaMonitor.Models
{
    /// <summary>
    /// Defines a color segment: color applies when data value >= Threshold.
    /// Segments must be stored sorted ascending by Threshold.
    /// </summary>
    public class SegmentColorEntry
    {
        /// <summary>The minimum value at which this color activates (inclusive).</summary>
        public float Threshold { get; set; }

        [JsonConverter(typeof(SKColorJsonConverter))]
        public SKColor Color { get; set; }

        public SegmentColorEntry() { }

        public SegmentColorEntry(float threshold, SKColor color)
        {
            Threshold = threshold;
            Color = color;
        }

        public SegmentColorEntry Clone() => new(Threshold, Color);
    }
}

```

---

### TelemetryData.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Models\TelemetryData.cs`

```
using System.Runtime.InteropServices;

namespace ForzaMonitor.Models
{
    // ─────────────────────────────────────────────────────────────────────────
    // Packet size constants
    // ─────────────────────────────────────────────────────────────────────────
    public static class TelemetryPacketSize
    {
        /// <summary>Sled-only packet (FH4 / FM7 sled output): 232 bytes</summary>
        public const int Sled = 232;

        /// <summary>Car-dash packet (FM7 / FH4 full): 311 bytes</summary>
        public const int Dash = 311;

        /// <summary>FM8 extended packet (includes TireWear): 327 bytes</summary>
        public const int DashFM8 = 327;
    }

    // ─────────────────────────────────────────────────────────────────────────
    // Sled format  –  first 232 bytes  (FM7 / FM8 compatible)
    // ─────────────────────────────────────────────────────────────────────────
    [StructLayout(LayoutKind.Sequential, Pack = 1)]
    public struct SledData
    {
        public int   IsRaceOn;                      // s32 offset 0
        public uint  TimestampMS;                   // u32 offset 4
        public float EngineMaxRpm;                  // f32 offset 8
        public float EngineIdleRpm;                 // f32 offset 12
        public float CurrentEngineRpm;              // f32 offset 16
        public float AccelerationX;                 // f32 offset 20 (right)
        public float AccelerationY;                 // f32 offset 24 (up / vertical)
        public float AccelerationZ;                 // f32 offset 28 (forward)
        public float VelocityX;                     // f32 offset 32
        public float VelocityY;                     // f32 offset 36
        public float VelocityZ;                     // f32 offset 40
        public float AngularVelocityX;              // f32 offset 44
        public float AngularVelocityY;              // f32 offset 48
        public float AngularVelocityZ;              // f32 offset 52
        public float Yaw;                           // f32 offset 56
        public float Pitch;                         // f32 offset 60
        public float Roll;                          // f32 offset 64
        public float NormalizedSuspensionTravelFL;  // f32 offset 68
        public float NormalizedSuspensionTravelFR;  // f32 offset 72
        public float NormalizedSuspensionTravelRL;  // f32 offset 76
        public float NormalizedSuspensionTravelRR;  // f32 offset 80
        public float TireSlipRatioFL;               // f32 offset 84
        public float TireSlipRatioFR;               // f32 offset 88
        public float TireSlipRatioRL;               // f32 offset 92
        public float TireSlipRatioRR;               // f32 offset 96
        public float WheelRotSpeedFL;               // f32 offset 100  (rad/s)
        public float WheelRotSpeedFR;               // f32 offset 104
        public float WheelRotSpeedRL;               // f32 offset 108
        public float WheelRotSpeedRR;               // f32 offset 112
        public float WheelOnRumbleStripFL;          // f32 offset 116
        public float WheelOnRumbleStripFR;          // f32 offset 120
        public float WheelOnRumbleStripRL;          // f32 offset 124
        public float WheelOnRumbleStripRR;          // f32 offset 128
        public float WheelInPuddleDepthFL;          // f32 offset 132
        public float WheelInPuddleDepthFR;          // f32 offset 136
        public float WheelInPuddleDepthRL;          // f32 offset 140
        public float WheelInPuddleDepthRR;          // f32 offset 144
        public float SurfaceRumbleFL;               // f32 offset 148
        public float SurfaceRumbleFR;               // f32 offset 152
        public float SurfaceRumbleRL;               // f32 offset 156
        public float SurfaceRumbleRR;               // f32 offset 160
        public float TireSlipAngleFL;               // f32 offset 164
        public float TireSlipAngleFR;               // f32 offset 168
        public float TireSlipAngleRL;               // f32 offset 172
        public float TireSlipAngleRR;               // f32 offset 176
        public float TireCombinedSlipFL;            // f32 offset 180
        public float TireCombinedSlipFR;            // f32 offset 184
        public float TireCombinedSlipRL;            // f32 offset 188
        public float TireCombinedSlipRR;            // f32 offset 192
        public float SuspensionTravelMetersFL;      // f32 offset 196
        public float SuspensionTravelMetersFR;      // f32 offset 200
        public float SuspensionTravelMetersRL;      // f32 offset 204
        public float SuspensionTravelMetersRR;      // f32 offset 208
        public uint  CarOrdinal;                    // u32 offset 212
        public uint  CarClass;                      // u32 offset 216
        public uint  CarPerformanceIndex;           // u32 offset 220
        public uint  DrivetrainType;               // u32 offset 224
        public uint  NumCylinders;                  // u32 offset 228
    }                                               // total = 232 bytes

    // ─────────────────────────────────────────────────────────────────────────
    // Dash extra fields  –  offsets 232–310  (FM7 / FH4 dash)
    // ─────────────────────────────────────────────────────────────────────────
    [StructLayout(LayoutKind.Sequential, Pack = 1)]
    public struct DashExtraData
    {
        public float  PositionX;                    // f32 offset 232
        public float  PositionY;                    // f32 offset 236
        public float  PositionZ;                    // f32 offset 240
        public float  Speed;                        // f32 offset 244  (m/s)
        public float  Power;                        // f32 offset 248  (W)
        public float  Torque;                       // f32 offset 252  (N·m)
        public float  TireTempFL;                   // f32 offset 256  (°F – raw from game)
        public float  TireTempFR;                   // f32 offset 260
        public float  TireTempRL;                   // f32 offset 264
        public float  TireTempRR;                   // f32 offset 268
        public float  Boost;                        // f32 offset 272
        public float  Fuel;                         // f32 offset 276  (0–1)
        public float  DistanceTraveled;             // f32 offset 280  (m)
        public float  BestLap;                      // f32 offset 284  (s)
        public float  LastLap;                      // f32 offset 288  (s)
        public float  CurrentLap;                   // f32 offset 292  (s)
        public float  CurrentRaceTime;              // f32 offset 296  (s)
        public ushort LapNumber;                    // u16 offset 300
        public byte   RacePosition;                 // u8  offset 302
        public byte   Accel;                        // u8  offset 303  (0–255)
        public byte   Brake;                        // u8  offset 304
        public byte   Clutch;                       // u8  offset 305
        public byte   HandBrake;                    // u8  offset 306
        public byte   Gear;                         // u8  offset 307
        public sbyte  Steer;                        // s8  offset 308  (-128…127)
        public byte   NormalizedDrivingLine;        // u8  offset 309
        public byte   NormalizedAIBrakeDifference;  // u8  offset 310
    }                                               // total extra = 79 bytes → cumulative 311

    // ─────────────────────────────────────────────────────────────────────────
    // FM8 tire-wear extension  –  offsets 311–326
    // ─────────────────────────────────────────────────────────────────────────
    [StructLayout(LayoutKind.Sequential, Pack = 1)]
    public struct DashFM8TireWear
    {
        public float TireWearFL;   // f32 offset 311  (0–1, 0=new, 1=fully worn)
        public float TireWearFR;   // f32 offset 315
        public float TireWearRL;   // f32 offset 319
        public float TireWearRR;   // f32 offset 323
    }                              // total extra = 16 bytes → cumulative 327
}

```

---

### TelemetrySnapshot.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Models\TelemetrySnapshot.cs`

```
namespace ForzaMonitor.Models
{
    /// <summary>
    /// One processed data point stored in the ring-buffer.
    /// Raw values are stored; unit conversion is handled by ChartDataTypeHelper.GetValue().
    ///
    /// Backward-compat notes
    /// ─────────────────────
    /// • SpeedKmh / PowerHP / Accel(0-1) / Brake(0-1) are kept so old .fjson
    ///   save files deserialise without error.
    /// • All new fields default to 0 / false; Newtonsoft.Json silently ignores
    ///   them when loading older files.
    /// </summary>
    public class TelemetrySnapshot
    {
        // ── Timing ────────────────────────────────────────────────────────
        public uint   TimestampMS      { get; set; }   // game system clock (ms)
        public float  CurrentLap       { get; set; }   // seconds in current lap  (-1 = not racing)
        public float  CurrentRaceTime  { get; set; }   // total race elapsed (s)
        public ushort LapNumber        { get; set; }
        public int    IsRaceOn         { get; set; }

        // ── Acceleration  (m/s²,  car-local axes) ─────────────────────────
        public float AccelerationX   { get; set; }     // right
        public float AccelerationY   { get; set; }     // up  (vertical)
        public float AccelerationZ   { get; set; }     // forward

        /// <summary>Magnitude of lateral+longitudinal acceleration = √(X²+Z²)  [m/s²]</summary>
        public float HorizontalAcceleration { get; set; }

        // ── Velocity (m/s) ────────────────────────────────────────────────
        public float VelocityX { get; set; }
        public float VelocityY { get; set; }
        public float VelocityZ { get; set; }

        // ── Orientation & angular velocity ────────────────────────────────
        public float Yaw              { get; set; }   // radians
        public float Pitch            { get; set; }
        public float Roll             { get; set; }
        public float AngularVelocityX { get; set; }
        public float AngularVelocityY { get; set; }
        public float AngularVelocityZ { get; set; }

        // ── Tire: Combined Slip (dimensionless) ───────────────────────────
        public float TireCombinedSlipFrontLeft  { get; set; }
        public float TireCombinedSlipFrontRight { get; set; }
        public float TireCombinedSlipRearLeft   { get; set; }
        public float TireCombinedSlipRearRight  { get; set; }

        // ── Tire: Slip Ratio ──────────────────────────────────────────────
        public float TireSlipRatioFrontLeft  { get; set; }
        public float TireSlipRatioFrontRight { get; set; }
        public float TireSlipRatioRearLeft   { get; set; }
        public float TireSlipRatioRearRight  { get; set; }

        // ── Tire: Slip Angle ──────────────────────────────────────────────
        public float TireSlipAngleFrontLeft  { get; set; }
        public float TireSlipAngleFrontRight { get; set; }
        public float TireSlipAngleRearLeft   { get; set; }
        public float TireSlipAngleRearRight  { get; set; }

        // ── Tire: Temperature  (°F — raw from game) ───────────────────────
        public float TireTempFrontLeft  { get; set; }
        public float TireTempFrontRight { get; set; }
        public float TireTempRearLeft   { get; set; }
        public float TireTempRearRight  { get; set; }

        // ── Tire: Wear  (0–1, 0 = new, 1 = fully worn)  FM8 only ─────────
        public float TireWearFrontLeft  { get; set; }
        public float TireWearFrontRight { get; set; }
        public float TireWearRearLeft   { get; set; }
        public float TireWearRearRight  { get; set; }

        // ── Suspension: Normalized Travel  (0–1) ─────────────────────────
        public float SuspensionFrontLeft  { get; set; }
        public float SuspensionFrontRight { get; set; }
        public float SuspensionRearLeft   { get; set; }
        public float SuspensionRearRight  { get; set; }

        // ── Wheel rotation speed  (rad/s) ─────────────────────────────────
        public float WheelRotSpeedFrontLeft  { get; set; }
        public float WheelRotSpeedFrontRight { get; set; }
        public float WheelRotSpeedRearLeft   { get; set; }
        public float WheelRotSpeedRearRight  { get; set; }

        // ── Engine / Powertrain ───────────────────────────────────────────
        public float Speed             { get; set; }  // m/s  (raw)
        public float Power             { get; set; }  // W    (raw)
        public float Torque            { get; set; }  // N·m
        public float CurrentEngineRpm  { get; set; }
        public float EngineMaxRpm      { get; set; }
        public float PowerKW           { get; set; }  // kW   (computed)
        public float Fuel              { get; set; }  // 0–1  (raw)

        // ── Controls: raw byte / sbyte values ────────────────────────────
        public byte  AccelRaw    { get; set; }   // 0–255
        public byte  BrakeRaw    { get; set; }
        public byte  ClutchRaw   { get; set; }
        public byte  HandBrakeRaw{ get; set; }
        public byte  GearRaw     { get; set; }   // 0=neutral, 1+= forward
        public sbyte SteerRaw    { get; set; }   // -128 … 127

        // ── Race / session info ───────────────────────────────────────────
        public ushort RacePosition    { get; set; }
        public float  DistanceTraveled{ get; set; }  // m
        public float  BestLap         { get; set; }  // s
        public float  LastLap         { get; set; }  // s
        public float  Boost           { get; set; }

        // ── Position in world ─────────────────────────────────────────────
        public float PositionX { get; set; }
        public float PositionY { get; set; }
        public float PositionZ { get; set; }

        // ── Backward-compat legacy fields  (kept for old .fjson files) ────
        /// <summary>Speed in km/h — kept for JSON backward compat.</summary>
        public float SpeedKmh { get; set; }

        /// <summary>Power in HP — kept for JSON backward compat.</summary>
        public float PowerHP  { get; set; }

        /// <summary>Throttle 0–1 — kept for JSON backward compat.</summary>
        public float Accel { get; set; }

        /// <summary>Brake 0–1 — kept for JSON backward compat.</summary>
        public float Brake { get; set; }

        // ── Internal / non-serialised ─────────────────────────────────────
        /// <summary>High-res local clock tick when this snapshot was received.</summary>
        public long LocalTimestampTicks { get; set; }
    }
}

```

---

### CrosshairSyncService.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Services\CrosshairSyncService.cs`

```
namespace ForzaMonitor.Services
{
    /// <summary>
    /// Service to synchronize crosshair position across multiple charts
    /// </summary>
    public class CrosshairSyncService
    {
        private double? _currentTimeSec;
        private bool _isActive;

        public event Action<double?>? OnCrosshairChanged;

        /// <summary>
        /// Current crosshair time in seconds (relative to base timestamp)
        /// </summary>
        public double? CurrentTimeSec
        {
            get => _currentTimeSec;
            set
            {
                if (_currentTimeSec != value)
                {
                    _currentTimeSec = value;
                    _isActive = value.HasValue;
                    OnCrosshairChanged?.Invoke(value);
                }
            }
        }

        public bool IsActive => _isActive;

        /// <summary>
        /// Source chart ID to prevent self-notification loops
        /// </summary>
        public string? SourceChartId { get; set; }

        public void Clear()
        {
            _currentTimeSec = null;
            _isActive = false;
            SourceChartId = null;
            OnCrosshairChanged?.Invoke(null);
        }
    }
}
```

---

### DataPersistenceService.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Services\DataPersistenceService.cs`

```
using System.IO;
using ForzaMonitor.Helpers;
using ForzaMonitor.Models;
using Newtonsoft.Json;

namespace ForzaMonitor.Services
{
    public static class DataPersistenceService
    {
        private static readonly JsonSerializerSettings _settings = new()
        {
            Formatting = Formatting.Indented,
            TypeNameHandling = TypeNameHandling.None,
            NullValueHandling = NullValueHandling.Ignore,
            Converters = { new SKColorJsonConverter() }
        };

        public class SaveData
        {
            public DateTime SaveTime { get; set; }
            public string Version { get; set; } = "1.0";
            public int SnapshotCount { get; set; }
            public TelemetrySnapshot[] Snapshots { get; set; } = Array.Empty<TelemetrySnapshot>();
            public List<ChartConfiguration> Charts { get; set; } = new();
        }

        public static async Task SaveAsync(string filePath, TelemetryDataStore dataStore, List<ChartConfiguration> charts)
        {
            var snapshots = dataStore.GetAllData();
            var saveData = new SaveData
            {
                SaveTime = DateTime.Now,
                SnapshotCount = snapshots.Length,
                Snapshots = snapshots,
                Charts = charts
            };

            var json = JsonConvert.SerializeObject(saveData, _settings);
            await File.WriteAllTextAsync(filePath, json);
        }

        public static async Task<SaveData?> LoadAsync(string filePath)
        {
            if (!File.Exists(filePath)) return null;
            var json = await File.ReadAllTextAsync(filePath);
            return JsonConvert.DeserializeObject<SaveData>(json, _settings);
        }
    }
}
```

---

### SimulatorService.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Services\SimulatorService.cs`

```
using System.Net;
using System.Net.Sockets;

namespace ForzaMonitor.Services
{
    public class SimulatorService : IDisposable
    {
        private CancellationTokenSource? _cts;
        private Task? _task;
        private UdpClient? _udp;

        public string TargetAddress { get; set; } = "127.0.0.1";
        public int TargetPort { get; set; } = 8000;
        public int SendRateHz { get; set; } = 100;
        public bool IsRunning { get; private set; }

        public event Action<string>? OnStatus;

        public void Start()
        {
            if (IsRunning) return;
            _cts = new CancellationTokenSource();
            _udp = new UdpClient();
            IsRunning = true;
            _task = Task.Run(() => Loop(_cts.Token), _cts.Token);
            OnStatus?.Invoke("模拟器已启动");
        }

        public void Stop()
        {
            if (!IsRunning) return;
            _cts?.Cancel();
            try { _udp?.Close(); } catch { }
            _udp?.Dispose();
            _udp = null;
            IsRunning = false;
            OnStatus?.Invoke("模拟器已停止");
        }

        private async Task Loop(CancellationToken ct)
        {
            var ep = new IPEndPoint(IPAddress.Parse(TargetAddress), TargetPort);
            var buf = new byte[311];
            var rng = new Random(42);

            uint tsMS = 0;
            float raceTime = 0, lapTime = 0;
            ushort lapNum = 0;
            float lapDur = 88f;

            // Driving state machine
            float speed = 0, targetSpeed = 0;
            float accel = 0, brake = 0;
            float steer = 0;
            int phase = 0; // 0=straight, 1=braking, 2=corner, 3=exit
            float phaseTimer = 0;
            float phaseDuration = 5f;

            int intervalMs = Math.Max(1, 1000 / Math.Max(1, SendRateHz));
            float dt = intervalMs / 1000f;

            while (!ct.IsCancellationRequested)
            {
                try
                {
                    tsMS += (uint)intervalMs;
                    raceTime += dt;
                    lapTime += dt;

                    if (lapTime >= lapDur)
                    {
                        lapTime = 0;
                        lapNum++;
                        lapDur = 82f + (float)(rng.NextDouble() * 20);
                    }

                    // Phase transitions
                    phaseTimer += dt;
                    if (phaseTimer >= phaseDuration)
                    {
                        phaseTimer = 0;
                        phase = (phase + 1) % 4;
                        phaseDuration = phase switch
                        {
                            0 => 4f + (float)(rng.NextDouble() * 6),   // straight
                            1 => 1.5f + (float)(rng.NextDouble() * 2), // braking
                            2 => 3f + (float)(rng.NextDouble() * 4),   // corner
                            3 => 2f + (float)(rng.NextDouble() * 3),   // exit
                            _ => 4f
                        };
                    }

                    float phaseProgress = Math.Clamp(phaseTimer / phaseDuration, 0, 1);

                    switch (phase)
                    {
                        case 0: // Straight
                            targetSpeed = 180 + (float)(rng.NextDouble() * 120);
                            accel = Lerp(accel, 0.85f + (float)(rng.NextDouble() * 0.15f), dt * 3);
                            brake = Lerp(brake, 0, dt * 5);
                            steer = Lerp(steer, (float)(rng.NextDouble() - 0.5) * 0.05f, dt * 2);
                            break;

                        case 1: // Braking
                            targetSpeed = 60 + (float)(rng.NextDouble() * 40);
                            accel = Lerp(accel, 0, dt * 8);
                            brake = Lerp(brake, 0.7f + (float)(rng.NextDouble() * 0.3f), dt * 6);
                            steer = Lerp(steer, (float)(rng.NextDouble() - 0.5) * 0.15f, dt * 2);
                            break;

                        case 2: // Corner
                            targetSpeed = 70 + (float)(rng.NextDouble() * 50);
                            accel = Lerp(accel, 0.3f + (float)(rng.NextDouble() * 0.3f), dt * 3);
                            brake = Lerp(brake, phaseProgress < 0.3 ? 0.2f : 0, dt * 4);
                            float cornerDir = MathF.Sin(lapNum * 1.7f) > 0 ? 1 : -1; // alternating L/R
                            steer = Lerp(steer, cornerDir * (0.3f + (float)(rng.NextDouble() * 0.4f)), dt * 2);
                            break;

                        case 3: // Corner exit
                            targetSpeed = 140 + (float)(rng.NextDouble() * 80);
                            accel = Lerp(accel, 0.9f + (float)(rng.NextDouble() * 0.1f), dt * 4);
                            brake = Lerp(brake, 0, dt * 6);
                            steer = Lerp(steer, steer * 0.3f, dt * 3);
                            break;
                    }

                    speed = Lerp(speed, targetSpeed, dt * (brake > 0.3f ? 3f : 1.5f));
                    speed += (float)(rng.NextDouble() - 0.5) * 1.5f;
                    speed = Math.Max(0, speed);
                    float speedMs = speed / 3.6f;

                    // Acceleration
                    float accForward = (targetSpeed - speed) * 0.3f + (float)(rng.NextDouble() - 0.5) * 1.5f;
                    float accLateral = steer * speed * 0.08f + (float)(rng.NextDouble() - 0.5) * 1f;
                    float accVertical = (float)(rng.NextDouble() - 0.5) * 3f;

                    // Tire slip - depends on phase
                    float baseSlip = phase switch
                    {
                        0 => 0.15f + (float)(rng.NextDouble() * 0.1),
                        1 => 0.4f + (float)(rng.NextDouble() * 0.3),
                        2 => 0.5f + (float)(rng.NextDouble() * 0.4),
                        3 => 0.3f + (float)(rng.NextDouble() * 0.4),
                        _ => 0.2f
                    };

                    float slipFL = baseSlip + Math.Abs(steer) * 0.3f + (float)(rng.NextDouble() * 0.15);
                    float slipFR = baseSlip + Math.Abs(steer) * 0.3f + (float)(rng.NextDouble() * 0.15);
                    float slipRL = baseSlip + accel * 0.4f + (float)(rng.NextDouble() * 0.2);
                    float slipRR = baseSlip + accel * 0.4f + (float)(rng.NextDouble() * 0.2);

                    // Occasional high slip events
                    if (rng.NextDouble() > 0.97)
                    {
                        int w = rng.Next(4);
                        float hs = 1.05f + (float)(rng.NextDouble() * 0.6);
                        switch (w)
                        {
                            case 0: slipFL = hs; break;
                            case 1: slipFR = hs; break;
                            case 2: slipRL = hs; break;
                            case 3: slipRR = hs; break;
                        }
                    }

                    float power = speed > 3 ? accel * (180000f + speed * 2500f) : 0;
                    float rpm = 1500f + speed * 35f + accel * 1000f + (float)(rng.NextDouble() * 300);

                    // Write packet
                    Array.Clear(buf);
                    W32(buf, 0, 1);                 // IsRaceOn
                    WU32(buf, 4, tsMS);
                    WF(buf, 8, 8000f);              // EngineMaxRpm
                    WF(buf, 12, 800f);              // EngineIdleRpm
                    WF(buf, 16, rpm);
                    WF(buf, 20, accLateral);        // AccelerationX (right)
                    WF(buf, 24, accVertical);       // AccelerationY (up)
                    WF(buf, 28, accForward);        // AccelerationZ (forward)
                    WF(buf, 32, speedMs * MathF.Sin(steer * 0.1f));
                    WF(buf, 36, 0);
                    WF(buf, 40, speedMs * MathF.Cos(steer * 0.1f));
                    WF(buf, 180, slipFL);
                    WF(buf, 184, slipFR);
                    WF(buf, 188, slipRL);
                    WF(buf, 192, slipRR);
                    WF(buf, 244, speedMs);          // Speed
                    WF(buf, 248, power);            // Power
                    WF(buf, 252, speed > 1 ? power / speedMs : 0); // Torque
                    WF(buf, 292, lapTime);
                    WF(buf, 296, raceTime);
                    BitConverter.TryWriteBytes(buf.AsSpan(300), lapNum);
                    buf[303] = (byte)(accel * 255);
                    buf[304] = (byte)(brake * 255);
                    buf[307] = (byte)Math.Clamp(speed / 50, 1, 6);

                    await _udp!.SendAsync(buf, buf.Length, ep);
                    await Task.Delay(intervalMs, ct);
                }
                catch (OperationCanceledException) { break; }
                catch (ObjectDisposedException) { break; }
                catch (Exception ex)
                {
                    OnStatus?.Invoke($"模拟器错误: {ex.Message}");
                    try { await Task.Delay(200, ct); } catch { break; }
                }
            }
        }

        private static float Lerp(float a, float b, float t) => a + (b - a) * Math.Clamp(t, 0, 1);
        private static void W32(byte[] b, int o, int v) => BitConverter.TryWriteBytes(b.AsSpan(o), v);
        private static void WU32(byte[] b, int o, uint v) => BitConverter.TryWriteBytes(b.AsSpan(o), v);
        private static void WF(byte[] b, int o, float v) => BitConverter.TryWriteBytes(b.AsSpan(o), v);

        public void Dispose() { Stop(); _cts?.Dispose(); }
    }
}
```

---

### TelemetryDataStore.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Services\TelemetryDataStore.cs`

```
using ForzaMonitor.Models;
using System.Diagnostics;

namespace ForzaMonitor.Services
{
    public class TelemetryDataStore
    {
        private TelemetrySnapshot[] _buffer;
        private int _head = 0;
        private int _count = 0;
        private readonly object _lock = new();
        private int _capacity;

        private uint _baseTimestampMS = 0;
        private bool _hasBaseTimestamp = false;
        private uint _lastPacketTimestampMS = 0;
        private int _uniquePhysicsSamples = 0;
        private int _samplesInLastSecond = 0;
        private Stopwatch _sampleStopwatch = Stopwatch.StartNew();

        public double CurrentSampleRate { get; private set; }
        public double PhysicsSampleRate { get; private set; }
        public int Count { get { lock (_lock) return _count; } }
        public uint BaseTimestampMS { get { lock (_lock) return _baseTimestampMS; } }

        public TelemetryDataStore(int maxDurationSeconds = 600, int sampleRate = 100)
        {
            _capacity = Math.Max(1000, maxDurationSeconds * sampleRate);
            _buffer = new TelemetrySnapshot[_capacity];
        }

        // === 补回 Resize 方法 ===
        public void Resize(int maxDurationSeconds, int sampleRate)
        {
            lock (_lock)
            {
                int newCapacity = Math.Max(1000, maxDurationSeconds * sampleRate);
                if (newCapacity == _capacity) return;

                var newBuffer = new TelemetrySnapshot[newCapacity];
                int copyCount = Math.Min(_count, newCapacity);

                for (int i = 0; i < copyCount; i++)
                {
                    int srcIdx = GetBufferIndex(_count - copyCount + i);
                    newBuffer[i] = _buffer[srcIdx];
                }

                _buffer = newBuffer;
                _capacity = newCapacity;
                _count = copyCount;
                _head = copyCount % newCapacity;
            }
        }
        // === 结束补回 ===

        public void Add(TelemetrySnapshot snapshot)
        {
            lock (_lock)
            {
                bool isUniqueFrame = snapshot.TimestampMS != _lastPacketTimestampMS;
                _lastPacketTimestampMS = snapshot.TimestampMS;

                if (isUniqueFrame)
                {
                    if (!_hasBaseTimestamp)
                    {
                        _baseTimestampMS = snapshot.TimestampMS;
                        _hasBaseTimestamp = true;
                    }
                    _buffer[_head] = snapshot;
                    _head = (_head + 1) % _capacity;
                    if (_count < _capacity) _count++;
                    _uniquePhysicsSamples++;
                }

                _samplesInLastSecond++;

                if (_sampleStopwatch.ElapsedMilliseconds >= 1000)
                {
                    double seconds = _sampleStopwatch.ElapsedMilliseconds / 1000.0;
                    CurrentSampleRate = _samplesInLastSecond / seconds;
                    PhysicsSampleRate = _uniquePhysicsSamples / seconds;
                    _samplesInLastSecond = 0;
                    _uniquePhysicsSamples = 0;
                    _sampleStopwatch.Restart();
                }
            }
        }

        public double GetLatestTimeSec()
        {
            lock (_lock)
            {
                if (_count == 0 || !_hasBaseTimestamp) return 0;
                int idx = (_head - 1 + _capacity) % _capacity;
                return (double)(_buffer[idx].TimestampMS - _baseTimestampMS) / 1000.0;
            }
        }

        public TelemetrySnapshot? GetLatest()
        {
            lock (_lock)
            {
                if (_count == 0) return null;
                return _buffer[(_head - 1 + _capacity) % _capacity];
            }
        }

        public TelemetrySnapshot? FindByRelativeTime(double relativeTimeSec)
        {
            lock (_lock)
            {
                if (_count == 0 || !_hasBaseTimestamp) return null;
                uint targetMS = _baseTimestampMS + (uint)(relativeTimeSec * 1000);
                int logicalIdx = BinarySearchByTimestamp(targetMS);
                return _buffer[GetBufferIndex(logicalIdx)];
            }
        }

        public (TelemetrySnapshot[] data, int count) GetDownsampledData(double startTimeSec, double endTimeSec, int maxPoints)
        {
            lock (_lock)
            {
                if (_count == 0 || !_hasBaseTimestamp)
                    return (Array.Empty<TelemetrySnapshot>(), 0);

                uint startMS = _baseTimestampMS + (uint)Math.Max(0, startTimeSec * 1000);
                uint endMS = _baseTimestampMS + (uint)Math.Max(0, endTimeSec * 1000);

                int startLogicalIdx = BinarySearchByTimestamp(startMS);
                int endLogicalIdx = BinarySearchByTimestamp(endMS);

                if (startLogicalIdx > 0) startLogicalIdx--;
                if (endLogicalIdx < _count - 1) endLogicalIdx++;

                int totalInRange = endLogicalIdx - startLogicalIdx + 1;
                if (totalInRange <= 0) return (Array.Empty<TelemetrySnapshot>(), 0);

                if (totalInRange <= maxPoints)
                {
                    var result = new TelemetrySnapshot[totalInRange];
                    for (int i = 0; i < totalInRange; i++)
                        result[i] = _buffer[GetBufferIndex(startLogicalIdx + i)];
                    return (result, totalInRange);
                }

                var sampled = new TelemetrySnapshot[maxPoints];
                float step = (float)totalInRange / (maxPoints - 1);
                for (int i = 0; i < maxPoints; i++)
                {
                    int lIdx = startLogicalIdx + (int)(i * step);
                    if (lIdx > endLogicalIdx) lIdx = endLogicalIdx;
                    sampled[i] = _buffer[GetBufferIndex(lIdx)];
                }
                return (sampled, maxPoints);
            }
        }

        private int GetBufferIndex(int logicalIndex)
        {
            int idx = (_head - _count + logicalIndex) % _capacity;
            if (idx < 0) idx += _capacity;
            return idx;
        }

        private int BinarySearchByTimestamp(uint targetMS)
        {
            int lo = 0, hi = _count - 1;
            int mid;
            while (lo <= hi)
            {
                mid = lo + (hi - lo) / 2;
                uint midVal = _buffer[GetBufferIndex(mid)].TimestampMS;
                if (midVal < targetMS) lo = mid + 1;
                else if (midVal > targetMS) hi = mid - 1;
                else return mid;
            }
            return Math.Clamp(lo, 0, _count - 1);
        }

        public void Clear()
        {
            lock (_lock)
            {
                _head = 0; _count = 0; _hasBaseTimestamp = false;
                _baseTimestampMS = 0; CurrentSampleRate = 0;
                _lastPacketTimestampMS = 0;
                _sampleStopwatch.Restart();
            }
        }

        public TelemetrySnapshot[] GetAllData()
        {
            lock (_lock)
            {
                var result = new TelemetrySnapshot[_count];
                for (int i = 0; i < _count; i++) result[i] = _buffer[GetBufferIndex(i)];
                return result;
            }
        }

        public void LoadData(TelemetrySnapshot[] data)
        {
            lock (_lock)
            {
                Clear();
                if (data.Length == 0) return;
                _capacity = Math.Max(_capacity, data.Length + 1000);
                _buffer = new TelemetrySnapshot[_capacity];
                Array.Copy(data, _buffer, data.Length);
                _count = data.Length;
                _head = _count % _capacity;
                _hasBaseTimestamp = true;
                _baseTimestampMS = data[0].TimestampMS;
                _lastPacketTimestampMS = data[^1].TimestampMS;
            }
        }
    }
}
```

---

### TelemetryParser.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Services\TelemetryParser.cs`

```
using ForzaMonitor.Models;

namespace ForzaMonitor.Services
{
    /// <summary>
    /// Parses raw UDP packets from Forza Motorsport 8 (and FM7/FH4 compat)
    /// into <see cref="TelemetrySnapshot"/> objects.
    ///
    /// Packet layout
    /// ──────────────
    ///   0 – 231  : Sled data  (232 bytes)
    /// 232 – 310  : Dash extra (79 bytes,  total 311)
    /// 311 – 326  : FM8 tire-wear extension (16 bytes, total 327)
    /// </summary>
    public static class TelemetryParser
    {
        public const int SLED_SIZE    = TelemetryPacketSize.Sled;
        public const int DASH_SIZE    = TelemetryPacketSize.Dash;
        public const int DASH_FM8SIZE = TelemetryPacketSize.DashFM8;

        public static TelemetrySnapshot? Parse(byte[] data)
        {
            if (data == null || data.Length < SLED_SIZE) return null;

            try
            {
                int isRaceOn = Read_s32(data, 0);
                if (isRaceOn == 0) return null;

                var s = new TelemetrySnapshot { IsRaceOn = isRaceOn };

                // ── Sled ──────────────────────────────────────────────────
                s.TimestampMS       = Read_u32(data,  4);
                s.EngineMaxRpm      = Read_f32(data,  8);
                s.CurrentEngineRpm  = Read_f32(data, 16);

                s.AccelerationX     = Read_f32(data, 20);
                s.AccelerationY     = Read_f32(data, 24);
                s.AccelerationZ     = Read_f32(data, 28);
                s.HorizontalAcceleration =
                    MathF.Sqrt(s.AccelerationX * s.AccelerationX +
                               s.AccelerationZ * s.AccelerationZ);

                s.VelocityX = Read_f32(data, 32);
                s.VelocityY = Read_f32(data, 36);
                s.VelocityZ = Read_f32(data, 40);

                s.AngularVelocityX = Read_f32(data, 44);
                s.AngularVelocityY = Read_f32(data, 48);
                s.AngularVelocityZ = Read_f32(data, 52);

                s.Yaw   = Read_f32(data, 56);
                s.Pitch = Read_f32(data, 60);
                s.Roll  = Read_f32(data, 64);

                s.SuspensionFrontLeft  = Read_f32(data, 68);
                s.SuspensionFrontRight = Read_f32(data, 72);
                s.SuspensionRearLeft   = Read_f32(data, 76);
                s.SuspensionRearRight  = Read_f32(data, 80);

                s.TireSlipRatioFrontLeft  = Read_f32(data,  84);
                s.TireSlipRatioFrontRight = Read_f32(data,  88);
                s.TireSlipRatioRearLeft   = Read_f32(data,  92);
                s.TireSlipRatioRearRight  = Read_f32(data,  96);

                s.WheelRotSpeedFrontLeft  = Read_f32(data, 100);
                s.WheelRotSpeedFrontRight = Read_f32(data, 104);
                s.WheelRotSpeedRearLeft   = Read_f32(data, 108);
                s.WheelRotSpeedRearRight  = Read_f32(data, 112);

                s.TireSlipAngleFrontLeft  = Read_f32(data, 164);
                s.TireSlipAngleFrontRight = Read_f32(data, 168);
                s.TireSlipAngleRearLeft   = Read_f32(data, 172);
                s.TireSlipAngleRearRight  = Read_f32(data, 176);

                s.TireCombinedSlipFrontLeft  = Read_f32(data, 180);
                s.TireCombinedSlipFrontRight = Read_f32(data, 184);
                s.TireCombinedSlipRearLeft   = Read_f32(data, 188);
                s.TireCombinedSlipRearRight  = Read_f32(data, 192);

                // ── Dash ──────────────────────────────────────────────────
                if (data.Length >= DASH_SIZE)
                {
                    s.PositionX = Read_f32(data, 232);
                    s.PositionY = Read_f32(data, 236);
                    s.PositionZ = Read_f32(data, 240);

                    s.Speed    = Read_f32(data, 244);   // m/s
                    s.SpeedKmh = s.Speed * 3.6f;         // backward-compat

                    s.Power   = Read_f32(data, 248);    // W
                    s.PowerKW = s.Power / 1000f;
                    s.PowerHP = s.Power / 745.699f;      // backward-compat

                    s.Torque = Read_f32(data, 252);

                    s.TireTempFrontLeft  = Read_f32(data, 256);   // °F
                    s.TireTempFrontRight = Read_f32(data, 260);
                    s.TireTempRearLeft   = Read_f32(data, 264);
                    s.TireTempRearRight  = Read_f32(data, 268);

                    s.Boost           = Read_f32(data, 272);
                    s.Fuel            = Read_f32(data, 276);
                    s.DistanceTraveled= Read_f32(data, 280);
                    s.BestLap         = Read_f32(data, 284);
                    s.LastLap         = Read_f32(data, 288);
                    s.CurrentLap      = Read_f32(data, 292);
                    s.CurrentRaceTime = Read_f32(data, 296);

                    s.LapNumber    = Read_u16(data, 300);
                    s.RacePosition = data[302];

                    s.AccelRaw     = data[303];
                    s.BrakeRaw     = data[304];
                    s.ClutchRaw    = data[305];
                    s.HandBrakeRaw = data[306];
                    s.GearRaw      = data[307];
                    s.SteerRaw     = (sbyte)data[308];

                    // backward-compat 0-1 fields
                    s.Accel = s.AccelRaw / 255f;
                    s.Brake = s.BrakeRaw / 255f;
                }

                // ── FM8 tire wear ─────────────────────────────────────────
                if (data.Length >= DASH_FM8SIZE)
                {
                    s.TireWearFrontLeft  = Read_f32(data, 311);
                    s.TireWearFrontRight = Read_f32(data, 315);
                    s.TireWearRearLeft   = Read_f32(data, 319);
                    s.TireWearRearRight  = Read_f32(data, 323);
                }

                s.LocalTimestampTicks = System.Diagnostics.Stopwatch.GetTimestamp();
                return s;
            }
            catch
            {
                return null;
            }
        }

        // ─── helpers ──────────────────────────────────────────────────────
        private static int   Read_s32(byte[] d, int o) => BitConverter.ToInt32(d, o);
        private static uint  Read_u32(byte[] d, int o) => BitConverter.ToUInt32(d, o);
        private static ushort Read_u16(byte[] d, int o) => BitConverter.ToUInt16(d, o);
        private static float Read_f32(byte[] d, int o) => BitConverter.ToSingle(d, o);
    }
}

```

---

### UdpTelemetryService.cs

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Services\UdpTelemetryService.cs`

```
using System.Net;
using System.Net.Sockets;
using ForzaMonitor.Models;

namespace ForzaMonitor.Services
{
    /// <summary>
    /// UDP listener for Forza telemetry data
    /// </summary>
    public class UdpTelemetryService : IDisposable
    {
        private UdpClient? _udpClient;
        private CancellationTokenSource? _cts;
        private Task? _receiveTask;
        private readonly TelemetryDataStore _dataStore;

        public string ListenAddress { get; set; } = "127.0.0.1";
        public int ListenPort { get; set; } = 8000;
        public bool IsRunning { get; private set; }

        public event Action<TelemetrySnapshot>? OnDataReceived;
        public event Action<string>? OnError;
        public event Action? OnStarted;
        public event Action? OnStopped;

        public UdpTelemetryService(TelemetryDataStore dataStore)
        {
            _dataStore = dataStore;
        }

        public void Start()
        {
            if (IsRunning) return;

            try
            {
                _cts = new CancellationTokenSource();

                var endpoint = new IPEndPoint(IPAddress.Parse(ListenAddress), ListenPort);
                _udpClient = new UdpClient();
                _udpClient.Client.SetSocketOption(SocketOptionLevel.Socket, SocketOptionName.ReuseAddress, true);
                _udpClient.Client.Bind(endpoint);
                _udpClient.Client.ReceiveBufferSize = 1024 * 1024; // 1MB buffer

                IsRunning = true;
                OnStarted?.Invoke();

                _receiveTask = Task.Run(() => ReceiveLoop(_cts.Token), _cts.Token);
            }
            catch (Exception ex)
            {
                IsRunning = false;
                OnError?.Invoke($"启动UDP监听失败: {ex.Message}");
            }
        }

        public void Stop()
        {
            if (!IsRunning) return;

            try
            {
                _cts?.Cancel();
                _udpClient?.Close();
                _udpClient?.Dispose();
                _udpClient = null;

                IsRunning = false;
                OnStopped?.Invoke();
            }
            catch (Exception ex)
            {
                OnError?.Invoke($"停止UDP监听失败: {ex.Message}");
            }
        }

        private async Task ReceiveLoop(CancellationToken token)
        {
            while (!token.IsCancellationRequested && _udpClient != null)
            {
                try
                {
                    var result = await _udpClient.ReceiveAsync(token);
                    var snapshot = TelemetryParser.Parse(result.Buffer);

                    if (snapshot != null)
                    {
                        _dataStore.Add(snapshot);
                        OnDataReceived?.Invoke(snapshot);
                    }
                }
                catch (OperationCanceledException)
                {
                    break;
                }
                catch (ObjectDisposedException)
                {
                    break;
                }
                catch (SocketException ex)
                {
                    if (!token.IsCancellationRequested)
                    {
                        OnError?.Invoke($"Socket错误: {ex.Message}");
                    }
                    break;
                }
                catch (Exception ex)
                {
                    if (!token.IsCancellationRequested)
                    {
                        OnError?.Invoke($"接收数据错误: {ex.Message}");
                    }
                }
            }
        }

        public void Dispose()
        {
            Stop();
            _cts?.Dispose();
        }
    }
}
```

---

### DarkTheme.xaml

`D:/CsharpDev/ForzaMonitorV2/ForzaMonitor\Themes\DarkTheme.xaml`

```
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml">

    <!-- Colors -->
    <Color x:Key="PrimaryBackgroundColor">#FF1E1E2E</Color>
    <Color x:Key="SecondaryBackgroundColor">#FF2A2A3C</Color>
    <Color x:Key="TertiaryBackgroundColor">#FF363649</Color>
    <Color x:Key="PrimaryTextColor">#FFCDD6F4</Color>
    <Color x:Key="SecondaryTextColor">#FFA6ADC8</Color>
    
    <!-- 加深强调色以确保白字清晰可见 -->
    <Color x:Key="AccentColor">#FF3B82F6</Color>
    <Color x:Key="AccentHoverColor">#FF60A5FA</Color>
    <Color x:Key="BorderColor">#FF45475A</Color>
    
    <Color x:Key="SuccessColor">#FF2E7D32</Color>
    <Color x:Key="DangerColor">#FFC62828</Color>
    <Color x:Key="WarningColor">#FFF9A825</Color>

    <SolidColorBrush x:Key="PrimaryBackgroundBrush" Color="{StaticResource PrimaryBackgroundColor}"/>
    <SolidColorBrush x:Key="SecondaryBackgroundBrush" Color="{StaticResource SecondaryBackgroundColor}"/>
    <SolidColorBrush x:Key="TertiaryBackgroundBrush" Color="{StaticResource TertiaryBackgroundColor}"/>
    <SolidColorBrush x:Key="PrimaryTextBrush" Color="{StaticResource PrimaryTextColor}"/>
    <SolidColorBrush x:Key="SecondaryTextBrush" Color="{StaticResource SecondaryTextColor}"/>
    <SolidColorBrush x:Key="AccentBrush" Color="{StaticResource AccentColor}"/>
    <SolidColorBrush x:Key="AccentHoverBrush" Color="{StaticResource AccentHoverColor}"/>
    <SolidColorBrush x:Key="BorderBrush" Color="{StaticResource BorderColor}"/>
    <SolidColorBrush x:Key="SuccessBrush" Color="{StaticResource SuccessColor}"/>
    <SolidColorBrush x:Key="DangerBrush" Color="{StaticResource DangerColor}"/>
    <SolidColorBrush x:Key="WarningBrush" Color="{StaticResource WarningColor}"/>

    <!-- Window Style -->
    <Style TargetType="Window">
        <Setter Property="Background" Value="{StaticResource PrimaryBackgroundBrush}"/>
        <Setter Property="Foreground" Value="{StaticResource PrimaryTextBrush}"/>
        <Setter Property="FontFamily" Value="Microsoft YaHei UI, Segoe UI, Arial"/>
        <Setter Property="FontSize" Value="14"/>
    </Style>

    <!-- ToolTip Style (高对比度) -->
    <Style TargetType="ToolTip">
        <Setter Property="Background" Value="#FF11111B"/>
        <Setter Property="Foreground" Value="White"/>
        <Setter Property="BorderBrush" Value="{StaticResource BorderBrush}"/>
        <Setter Property="BorderThickness" Value="1"/>
        <Setter Property="Padding" Value="8,4"/>
        <Setter Property="FontSize" Value="12"/>
        <Setter Property="FontFamily" Value="Microsoft YaHei UI, Segoe UI"/>
        <Setter Property="Placement" Value="Mouse"/>
        <Setter Property="HasDropShadow" Value="True"/>
    </Style>

    <!-- Button Style -->
    <Style TargetType="Button">
        <Setter Property="Background" Value="{StaticResource TertiaryBackgroundBrush}"/>
        <Setter Property="Foreground" Value="{StaticResource PrimaryTextBrush}"/>
        <Setter Property="BorderBrush" Value="{StaticResource BorderBrush}"/>
        <Setter Property="BorderThickness" Value="1"/>
        <Setter Property="Padding" Value="12,6"/>
        <Setter Property="Margin" Value="3"/>
        <Setter Property="FontSize" Value="13"/>
        <Setter Property="FontFamily" Value="Microsoft YaHei UI, Segoe UI"/>
        <Setter Property="Cursor" Value="Hand"/>
        <Setter Property="Template">
            <Setter.Value>
                <ControlTemplate TargetType="Button">
                    <Border x:Name="border"
                            Background="{TemplateBinding Background}" 
                            BorderBrush="{TemplateBinding BorderBrush}" 
                            BorderThickness="{TemplateBinding BorderThickness}"
                            CornerRadius="4"
                            Padding="{TemplateBinding Padding}">
                        <ContentPresenter HorizontalAlignment="Center" VerticalAlignment="Center"/>
                    </Border>
                    <ControlTemplate.Triggers>
                        <Trigger Property="IsMouseOver" Value="True">
                            <Setter TargetName="border" Property="Background" Value="{StaticResource AccentBrush}"/>
                            <Setter Property="Foreground" Value="White"/>
                        </Trigger>
                        <Trigger Property="IsPressed" Value="True">
                            <Setter TargetName="border" Property="Background" Value="{StaticResource AccentHoverBrush}"/>
                            <Setter Property="Foreground" Value="White"/>
                        </Trigger>
                        <Trigger Property="IsEnabled" Value="False">
                            <Setter Property="Opacity" Value="0.5"/>
                        </Trigger>
                    </ControlTemplate.Triggers>
                </ControlTemplate>
            </Setter.Value>
        </Setter>
    </Style>

    <!-- Accent Button Style -->
    <Style x:Key="AccentButton" TargetType="Button" BasedOn="{StaticResource {x:Type Button}}">
        <Setter Property="Background" Value="{StaticResource AccentBrush}"/>
        <Setter Property="Foreground" Value="White"/>
        <Setter Property="FontWeight" Value="SemiBold"/>
        <Style.Triggers>
            <Trigger Property="IsMouseOver" Value="True">
                <Setter Property="Background" Value="{StaticResource AccentHoverBrush}"/>
                <Setter Property="Foreground" Value="White"/>
            </Trigger>
        </Style.Triggers>
    </Style>

    <!-- Success Button Style -->
    <Style x:Key="SuccessButton" TargetType="Button" BasedOn="{StaticResource {x:Type Button}}">
        <Setter Property="Background" Value="{StaticResource SuccessBrush}"/>
        <Setter Property="Foreground" Value="White"/>
        <Setter Property="FontWeight" Value="SemiBold"/>
        <Style.Triggers>
            <Trigger Property="IsMouseOver" Value="True">
                <Setter Property="Background" Value="#FF388E3C"/>
                <Setter Property="Foreground" Value="White"/>
            </Trigger>
        </Style.Triggers>
    </Style>

    <!-- Danger Button Style -->
    <Style x:Key="DangerButton" TargetType="Button" BasedOn="{StaticResource {x:Type Button}}">
        <Setter Property="Background" Value="{StaticResource DangerBrush}"/>
        <Setter Property="Foreground" Value="White"/>
        <Setter Property="FontWeight" Value="SemiBold"/>
        <Style.Triggers>
            <Trigger Property="IsMouseOver" Value="True">
                <Setter Property="Background" Value="#FFD32F2F"/>
                <Setter Property="Foreground" Value="White"/>
            </Trigger>
        </Style.Triggers>
    </Style>

    <!-- TextBox Style -->
    <Style TargetType="TextBox">
        <Setter Property="Background" Value="{StaticResource TertiaryBackgroundBrush}"/>
        <Setter Property="Foreground" Value="{StaticResource PrimaryTextBrush}"/>
        <Setter Property="BorderBrush" Value="{StaticResource BorderBrush}"/>
        <Setter Property="BorderThickness" Value="1"/>
        <Setter Property="Padding" Value="6,4"/>
        <Setter Property="FontSize" Value="13"/>
        <Setter Property="FontFamily" Value="Microsoft YaHei UI, Segoe UI"/>
        <Setter Property="CaretBrush" Value="{StaticResource PrimaryTextBrush}"/>
        <Setter Property="SelectionBrush" Value="{StaticResource AccentBrush}"/>
        <Setter Property="Template">
            <Setter.Value>
                <ControlTemplate TargetType="TextBox">
                    <Border Background="{TemplateBinding Background}" 
                            BorderBrush="{TemplateBinding BorderBrush}" 
                            BorderThickness="{TemplateBinding BorderThickness}"
                            CornerRadius="4">
                        <ScrollViewer x:Name="PART_ContentHost" Margin="0"/>
                    </Border>
                </ControlTemplate>
            </Setter.Value>
        </Setter>
    </Style>

    <!-- CheckBox Style -->
    <Style TargetType="CheckBox">
        <Setter Property="Foreground" Value="{StaticResource PrimaryTextBrush}"/>
        <Setter Property="FontSize" Value="13"/>
        <Setter Property="FontFamily" Value="Microsoft YaHei UI, Segoe UI"/>
        <Setter Property="Margin" Value="3"/>
        <Setter Property="VerticalContentAlignment" Value="Center"/>
    </Style>

    <!-- ComboBox Style -->
    <Style TargetType="ComboBox">
        <Setter Property="Background" Value="{StaticResource TertiaryBackgroundBrush}"/>
        <Setter Property="Foreground" Value="{StaticResource PrimaryTextBrush}"/>
        <Setter Property="BorderBrush" Value="{StaticResource BorderBrush}"/>
        <Setter Property="BorderThickness" Value="1"/>
        <Setter Property="Padding" Value="6,4"/>
        <Setter Property="FontSize" Value="13"/>
        <Setter Property="FontFamily" Value="Microsoft YaHei UI, Segoe UI"/>
    </Style>

    <!-- Label Style -->
    <Style TargetType="Label">
        <Setter Property="Foreground" Value="{StaticResource PrimaryTextBrush}"/>
        <Setter Property="FontSize" Value="13"/>
        <Setter Property="FontFamily" Value="Microsoft YaHei UI, Segoe UI"/>
        <Setter Property="Padding" Value="2"/>
    </Style>

    <!-- TextBlock Style -->
    <Style TargetType="TextBlock">
        <Setter Property="Foreground" Value="{StaticResource PrimaryTextBrush}"/>
        <Setter Property="FontSize" Value="13"/>
        <Setter Property="FontFamily" Value="Microsoft YaHei UI, Segoe UI"/>
    </Style>

    <!-- GroupBox Style -->
    <Style TargetType="GroupBox">
        <Setter Property="BorderBrush" Value="{StaticResource BorderBrush}"/>
        <Setter Property="BorderThickness" Value="1"/>
        <Setter Property="Foreground" Value="{StaticResource AccentBrush}"/>
        <Setter Property="FontSize" Value="13"/>
        <Setter Property="FontFamily" Value="Microsoft YaHei UI, Segoe UI"/>
        <Setter Property="Margin" Value="4"/>
        <Setter Property="Padding" Value="6"/>
    </Style>

    <!-- ScrollViewer/ScrollBar -->
    <Style TargetType="ScrollViewer">
        <Setter Property="Background" Value="Transparent"/>
    </Style>

    <!-- TabControl Style -->
    <Style TargetType="TabControl">
        <Setter Property="Background" Value="{StaticResource SecondaryBackgroundBrush}"/>
        <Setter Property="BorderBrush" Value="{StaticResource BorderBrush}"/>
        <Setter Property="Foreground" Value="{StaticResource PrimaryTextBrush}"/>
        <Setter Property="FontFamily" Value="Microsoft YaHei UI, Segoe UI"/>
    </Style>

    <Style TargetType="TabItem">
        <Setter Property="Background" Value="{StaticResource TertiaryBackgroundBrush}"/>
        <Setter Property="Foreground" Value="{StaticResource SecondaryTextBrush}"/>
        <Setter Property="FontFamily" Value="Microsoft YaHei UI, Segoe UI"/>
        <Setter Property="Padding" Value="12,6"/>
        <Setter Property="FontSize" Value="13"/>
        <Style.Triggers>
            <Trigger Property="IsSelected" Value="True">
                <Setter Property="Foreground" Value="{StaticResource AccentBrush}"/>
            </Trigger>
        </Style.Triggers>
    </Style>

    <!-- Separator -->
    <Style TargetType="Separator">
        <Setter Property="Background" Value="{StaticResource BorderBrush}"/>
        <Setter Property="Margin" Value="0,4"/>
    </Style>

</ResourceDictionary>
```

