## Component

UiTest框架在API9中，Component类代表了UI界面上的一个控件，提供控件属性获取，控件点击，滑动查找，文本注入等API。

该类提供的所有方法都使用Promise方式作为异步方法，需使用await调用。

### click

```typescript
click(): Promise<void>
```
控件对象进行点击操作。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Driver, ON, Component } from '@kit.TestKit';
async function demo() {
  let driver:Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  await button.click();
}
```
### doubleClick

```typescript
doubleClick(): Promise<void>
```
控件对象进行双击操作。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import {Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  await button.doubleClick();
}
```
### longClick

```typescript
longClick(): Promise<void>
```
控件对象进行长按操作。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  await button.longClick();
}
```
### getId

```typescript
getId(): Promise<string>
```
获取控件对象的id值。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<string> | 以Promise形式返回的控件的id值。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  let id = await button.getId();
}
```
### getText

```typescript
getText(): Promise<string>
```
获取控件对象的文本信息。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<string> | 以Promise形式返回控件的文本信息。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  let text = await button.getText();
}
```
### getType

```typescript
getType(): Promise<string>
```
获取控件对象的控件类型。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<string> | 以Promise形式返回控件的类型。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  let type = await button.getType();
}
```
### getBounds

```typescript
getBounds(): Promise<Rect>
```
获取控件对象的边框信息。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<Rect> | 以Promise形式返回控件对象的边框信息。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  let rect = await button.getBounds();
}
```
### getBoundsCenter

```typescript
getBoundsCenter(): Promise<Point>
```
获取控件对象所占区域的中心点信息。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<Point> | 以Promise形式返回控件对象所占区域的中心点信息。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  let point = await button.getBoundsCenter();
}
```
### isClickable

```typescript
isClickable(): Promise<boolean>
```
获取控件对象可点击属性。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件对象是否可点击，true：可点击，false：不可点击。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  if(await button.isClickable()) {
    console.info('This button can be Clicked');
  } else {
    console.info('This button can not be Clicked');
  }
}

### isLongClickable

```typescript
isLongClickable(): Promise<boolean>
```
获取控件对象可长按点击属性。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件对象是否可长按点击，true：可长按点击，false：不可长按点击。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  if(await button.isLongClickable()) {
    console.info('This button can longClick');
  } else {
    console.info('This button can not longClick');
  }
}

```
### isChecked

```typescript
isChecked(): Promise<boolean>
```
获取控件对象被勾选状态。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件对象被勾选状态，true：被勾选，false：未被勾选。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let checkBox: Component = await driver.findComponent(ON.type('Checkbox'));
  if(await checkBox.isChecked()) {
    console.info('This checkBox is checked');
    console.info('This checkBox is not checked');
  }
}
```
### isCheckable

```typescript
isCheckable(): Promise<boolean>
```
获取控件对象能否被勾选属性。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件对象能否可被勾选属性，true：可被勾选，false：不可被勾选。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let checkBox: Component = await driver.findComponent(ON.type('Checkbox'));
  if(await checkBox.isCheckable()) {
    console.info('This checkBox is checkable');
  } else {
    console.info('This checkBox is not checkable');
  }
}
```

### isScrollable

```typescript
isScrollable(): Promise<boolean>
```
获取控件对象可滑动属性。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件对象是否可滑动，true：可滑动，false：不可滑动。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let scrollBar: Component = await driver.findComponent(ON.scrollable(true));
  if(await scrollBar.isScrollable()) {
    console.info('This scrollBar can be operated');
    console.info('This scrollBar can not be operated');
  }
}
```
### isEnabled

```typescript
isEnabled(): Promise<boolean>
```
获取控件使能状态。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件使能状态，true：使能，false：未使能。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  if(await button.isEnabled()) {
    console.info('This button can be operated');
    console.info('This button can not be operated');
  }
}
```

### isFocused

```typescript
isFocused(): Promise<boolean>
```
判断控件对象获焦状态。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件对象获焦状态，true：获焦，false：未获焦。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  if(await button.isFocused()) {
    console.info('This button is focused');
    console.info('This button is not focused');
  }
}
```

### isSelected

```typescript
isSelected(): Promise<boolean>
```
获取控件对象被选中状态。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件对象被选中状态，true：被选中，false：未被选中。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  if(await button.isSelected()) {
    console.info('This button is selected');
  } else {
    console.info('This button is not selected');
  }
}
```
### inputText

```typescript
inputText(text: string): Promise<void>
```
向控件中输入文本(适用于文本框控件)。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| text | string | 是 | 输入的文本信息，当前支持英文、中文和特殊字符。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let text: Component = await driver.findComponent(ON.text('hello world'));
  await text.inputText('123');
}
```
### clearText

```typescript
clearText(): Promise<void>
```
清除控件的文本信息(适用于文本框控件)。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let text: Component = await driver.findComponent(ON.text('hello world'));
  await text.clearText();
}
```
### scrollSearch

```typescript
scrollSearch(on: On): Promise<Component>
```
在控件上滑动查找目标控件(适用支持滑动的控件)。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| on | On | 是 | 目标控件的属性要求。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<Component> | 以Promise形式返回找到的目标控件对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let scrollBar: Component = await driver.findComponent(ON.type('Scroll'));
  let button = await scrollBar.scrollSearch(ON.text('next page'));
}
```
### scrollToTop

```typescript
scrollToTop(speed?: number): Promise<void>
```
在控件上滑动到顶部(适用支持滑动的控件)。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| speed | number | 否 | 滑动速率，范围：200-40000，不在范围内设为默认值为600，单位：像素点/秒。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types; 2. Parameter verification failed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let scrollBar: Component = await driver.findComponent(ON.type('Scroll'));
  await scrollBar.scrollToTop();
}
```
### scrollToBottom

```typescript
scrollToBottom(speed?: number): Promise<void>
```
在控件上滑动到底部(适用支持滑动的控件)。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| speed | number | 否 | 滑动速率，范围：200-40000，不在范围内设为默认值为600，单位：像素点/秒。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types; 2. Parameter verification failed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let scrollBar: Component = await driver.findComponent(ON.type('Scroll'));
  await scrollBar.scrollToBottom();
}
```
### dragTo

```typescript
dragTo(target: Component): Promise<void>
```
将控件拖拽至目标控件处。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| target | Component | 是 | 目标控件。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  let text: Component = await driver.findComponent(ON.text('hello world'));
  await button.dragTo(text);
}
```
### pinchOut

```typescript
pinchOut(scale: number): Promise<void>
```
将控件按指定的比例进行捏合放大。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| scale | number | 是 | 指定放大的比例。取值范围大于1。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let image: Component = await driver.findComponent(ON.type('Image'));
  await image.pinchOut(1.5);
}
```
### pinchIn

```typescript
pinchIn(scale: number): Promise<void>
```
将控件按指定的比例进行捏合缩小。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| scale | number | 是 | 指定缩小的比例。取值范围为0~1。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let image: Component = await driver.findComponent(ON.type('Image'));
  await image.pinchIn(0.5);
}
```
### getDescription

```typescript
getDescription(): Promise<string>
```
获取控件对象的描述信息，使用Promise异步回调。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<string> | Promise对象，返回控件的描述信息。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.type('Button'));
  let description = await button.getDescription();
}
```