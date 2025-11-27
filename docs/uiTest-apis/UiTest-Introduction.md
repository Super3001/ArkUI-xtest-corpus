## UiTest Introduction

更新时间: 2025-03-14 17:23

UiTest提供模拟UI操作的能力，供开发者在测试场景使用，主要支持如点击、双击、长按、滑动等UI操作能力。

该模块提供以下功能：

On：提供控件特征描述能力，用于控件筛选匹配查找。
Component：代表UI界面上的指定控件，提供控件属性获取，控件点击，滑动查找，文本注入等能力。
Driver：入口类，提供控件匹配/查找，按键注入，坐标点击/滑动，截图等能力。
UiWindow：入口类，提供窗口属性获取，窗口拖动、调整窗口大小等能力。
By：提供控件特征描述能力，用于控件筛选匹配查找。从API version 9开始不再维护，建议使用On。
UiComponent：代表UI界面上的指定控件，提供控件属性获取，控件点击，滑动查找，文本注入等能力。从API version 9开始不再维护，建议使用Component。
UiDriver：入口类，提供控件匹配/查找，按键注入，坐标点击/滑动，截图等能力。从API version 9开始不再维护，建议使用Driver。

说明

本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
本模块接口在自动化测试脚本中使用。
本模块接口不支持并发调用。
本模块接口适用于手机、平板、2in1设备。

### 导入模块

```typescript
import { UiComponent, UiDriver, Component, Driver, UiWindow, ON, BY, MatchPattern, DisplayRotation, ResizeDirection, WindowMode, PointerMatrix, UiDirection, MouseButton, UIElementInfo, UIEventObserver } from '@kit.TestKit';
```