# CATIA Companion 安装配置说明

## 文件说明

| 文件 | 用途 |
|---|---|
| `CATIA Companion.exe` | 主程序 |
| `PoJie/CatPlus.dll` | CATIA 插件（需放入 CATIA 安装目录） |
| `PoJie/PatchFlexlm.dll` | FlexLM 许可证补丁 |
| `PoJie/license.lic` | 许可证文件（支持 R24~R28） |
| `PoJie/CATIA.CATNls` | CATIA 本地化配置 |
| `PoJie/msvcp110.dll` | VC++ 2012 运行库 |
| `ISO.xml` | ISO 制图标准配置（工程图样式） |
| `ChangFangSong.ttf` | 仿宋字体（可安装到系统） |

## 安装步骤

### 1. 安装字体（可选）

将 `ChangFangSong.ttf` 复制到 `C:\Windows\Fonts\`，或右键 → 安装。

### 2. 复制破解文件

将 `PoJie\` 文件夹下所有文件复制到 CATIA 安装目录的 `win_b64\code\bin\` 下：

```
C:\Program Files\Dassault Systemes\BXX\win_b64\code\bin\
```

（BXX 对应版本号，如 R28、R27 等）

### 3. 配置许可证

将 `PoJie\license.lic` 复制到 FlexLM 配置目录，或通过环境变量指定路径：

```
变量名: CATLIC
变量值: <存放 license.lic 的目录路径>
```

### 4. 导入制图标准（可选）

打开 CATIA → Tools → Standards → 导入 `ISO.xml`。

### 5. 运行主程序

以管理员身份运行 `CATIA Companion.exe`。

## 许可证支持列表

- AF_CATIA_R24
- AF_CATIA_R25
- AF_CATIA_R26
- AF_CATIA_R27
- AF_CATIA_R28
- AF_WIN_PATCH
- AF_CN_AFPLUS_P
- AF_CN_AFPLUS_T
