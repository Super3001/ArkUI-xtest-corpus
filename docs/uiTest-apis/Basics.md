## UiTest Introduction

### 导入模块

```typescript
import { UiComponent, UiDriver, Component, Driver, UiWindow, ON, BY, MatchPattern, DisplayRotation, ResizeDirection, WindowMode, PointerMatrix, UiDirection, MouseButton, UIElementInfo, UIEventObserver } from '@kit.TestKit';
```

## DisplayRotation

设备显示器的显示方向。


| 名称 | 值 | 说明 |
| ---- | ---- | ---- |
| ROTATION_0 | 0 | 设备显示器不旋转，初始形态垂直显示。 |
| ROTATION_90 | 1 | 设备显示器顺时针旋转90°，水平显示。 |
| ROTATION_180 | 2 | 设备显示器顺时针旋转180°，逆向垂直显示。 |
| ROTATION_270 | 3 | 设备显示器顺时针旋转270°，逆向水平显示。 |

## MatchPattern

控件属性支持的匹配模式。

| 名称 | 值 | 说明 |
| ---- | ---- | ---- |
| EQUALS | 0 | 等于给定值。 |
| CONTAINS | 1 | 包含给定值。 |
| STARTS_WITH | 2 | 以给定值开始。 |
| ENDS_WITH | 3 | 以给定值结束。 |

## MouseButton

模拟注入的鼠标按钮。

| 名称 | 值 | 说明 |
| ---- | ---- | ---- |
| MOUSE_BUTTON_LEFT | 0 | 鼠标左键。 |
| MOUSE_BUTTON_RIGHT | 1 | 鼠标右键。 |
| MOUSE_BUTTON_MIDDLE | 2 | 鼠标中间键。 |

UIElementInfo
UI事件的相关信息。

| 名称 | 类型 | 可读 | 可写 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| bundleName | string | 是 | 否 | 归属应用的包名。 |
| type | string | 是 | 否 | 控件/窗口类型。 |
| text | string | 是 | 否 | 控件/窗口的文本信息。 |

## Point

坐标点信息。

| 名称 | 类型 | 可读 | 可写 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| x | number | 是 | 否 | 坐标点的横坐标。 |
| y | number | 是 | 否 | 坐标点的纵坐标。 |

## Rect

控件的边框信息。

| 名称 | 类型 | 可读 | 可写 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| left | number | 是 | 否 | 控件边框的左上角的X坐标。 |
| top | number | 是 | 否 | 控件边框的左上角的Y坐标。 |
| right | number | 是 | 否 | 控件边框的右下角的X坐标。 |
| bottom | number | 是 | 否 | 控件边框的右下角的Y坐标。 |

## ResizeDirection

窗口调整大小的方向。

| 名称 | 值 | 说明 |
| ---- | ---- | ---- |
| LEFT | 0 | 左方。 |
| RIGHT | 1 | 右方。 |
| UP | 2 | 上方。 |
| DOWN | 3 | 下方。 |
| LEFT_UP | 4 | 左上方。 |
| LEFT_DOWN | 5 | 左下方。 |
| RIGHT_UP | 6 | 右上方。 |
| RIGHT_DOWN | 7 | 右下方。 |

## UiDirection

进行抛滑等UI操作时的方向。

| 名称 | 值 | 说明 |
| ---- | ---- | ---- |
| LEFT | 0 | 向左。 |
| RIGHT | 1 | 向右。 |
| UP | 2 | 向上。 |
| DOWN | 3 | 向下。 |

## WindowFilter

窗口的标志属性信息。

| 名称 | 类型 | 可读 | 可写 | 说明 |
| ---- | ---- | ---- | ---- | ---- |
| bundleName | string | 是 | 否 |  |

窗口归属应用的包名。

| title | string | 是 | 否 |  |
| ---- | ---- | ---- | ---- | ---- |

窗口的标题信息。

| focused | boolean | 是 | 否 |  |
| ---- | ---- | ---- | ---- | ---- |

窗口是否处于获焦状态。

| actived(deprecated) | boolean | 是 | 否 |  |
| ---- | ---- | ---- | ---- | ---- |

窗口是否正与用户进行交互。

从API11开始，名称变更为active。

| active | boolean | 是 | 否 |  |
| ---- | ---- | ---- | ---- | ---- |

窗口是否正与用户进行交互。

## WindowMode

窗口的窗口模式。


| 名称 | 值 | 说明 |
| ---- | ---- | ---- |
| FULLSCREEN | 0 | 全屏模式。 |
| PRIMARY | 1 | 主窗口。 |
| SECONDARY | 2 | 第二窗口。 |
| FLOATING | 3 | 浮动窗口。 |