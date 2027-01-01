# 构建插件 / Build the plugin

[简体中文说明](README.md) · [English guide](README.en.md)

下面的命令使用 **PowerShell 7 和 JDK 25**。在仓库根目录运行，先把前两行改成本机路径。使用一个已启动过 CraftEngine 的独立 Paper 26.3 测试服目录，保留同一版本的 `libraries/`、`versions/`、`plugins/CraftEngine.jar` 和 `plugins/CraftEngine/libs/`。本次验证使用 Paper 26.3 build 205、CraftEngine 26.10-SNAPSHOT 和 CoreProtect 24.1 编译依赖。

Run the commands below in **PowerShell 7 with JDK 25** from the repository root. Edit the first two paths. Use a clean Paper 26.3 server directory that has already started with CraftEngine. Keep its matching `libraries/`, `versions/`, `plugins/CraftEngine.jar` and `plugins/CraftEngine/libs/`. The tested compile dependencies are Paper 26.3 build 205, CraftEngine 26.10-SNAPSHOT and CoreProtect 24.1.

```powershell
$server = 'D:/paper-26.3'
$coreProtect = 'D:/deps/CoreProtect-24.1.jar'
$ErrorActionPreference = 'Stop'
$classes = New-Item -ItemType Directory -Path "build/classes-$([guid]::NewGuid())" -Force
$jars = @("$server/plugins/CraftEngine.jar", $coreProtect)
$jars += (Get-ChildItem "$server/plugins/CraftEngine/libs", "$server/libraries", "$server/versions" -Recurse -File -Filter *.jar).FullName
$classpath = ($jars -join [IO.Path]::PathSeparator).Replace('\','/')
$files = Get-ChildItem src/main/java -Recurse -File -Filter *.java
@(
    '-encoding UTF-8 --release 25 -proc:none'
    "-cp `"$classpath`""
    "-d `"$($classes.FullName.Replace('\','/'))`""
    $files | ForEach-Object { '"' + $_.FullName.Replace('\','/') + '"' }
) | Set-Content build/javac.args -Encoding utf8NoBOM
javac '@build/javac.args'
if ($LASTEXITCODE) { throw 'Compilation failed' }
jar --create --file build/CE-Addon-StorageDrawers.jar -C $classes.FullName . -C src/main/resources .
if ($LASTEXITCODE) { throw 'Packaging failed' }
```

产物为 `build/CE-Addon-StorageDrawers.jar`。编译时需要 CoreProtect JAR，运行时可以不安装。若需容器日志和查询功能，选择支持当前 Paper 版本的 CoreProtect 构建。仓库根目录的 [CE 包](CE-Addon-StorageDrawers-CE-resources.zip) 单独安装。

The output is `build/CE-Addon-StorageDrawers.jar`. CoreProtect is required to compile the integration and optional at runtime. For logging and inspection, install a CoreProtect build compatible with your Paper version. Install the [CE pack](CE-Addon-StorageDrawers-CE-resources.zip) separately.
