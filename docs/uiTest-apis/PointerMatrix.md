## PointerMatrix

存储多指操作中每根手指每一步动作的坐标点及其行为的二维数组。

### create

```typescript
static create(fingers: number, steps: number): PointerMatrix
```
静态方法，构造一个PointerMatrix对象，并返回该对象。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| fingers | number | 是 | 多指操作中注入的手指数，取值范围：[1,10]。 |
| steps | number | 是 | 每根手指操作的步骤数，取值范围：[1,1000]。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| PointerMatrix | 返回构造的PointerMatrix对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { PointerMatrix } from '@kit.TestKit';
async function demo() {
  let pointerMatrix: PointerMatrix = PointerMatrix.create(2,3);
}
```
### setPoint

```typescript
setPoint(finger: number, step: number, point: Point): void
```
设置PointerMatrix对象中指定手指和步骤对应动作的坐标点。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| finger | number | 是 | 手指的序号。 |
| step | number | 是 | 步骤的序号。 |
| point | Point | 是 | 该行为的坐标点。建议相邻的坐标点距离在10至80像素点范围内。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { PointerMatrix } from '@kit.TestKit';
async function demo() {
  let pointers: PointerMatrix = PointerMatrix.create(2,5);
  pointers.setPoint(0,0,{x:250,y:480});
  pointers.setPoint(0,1,{x:250,y:440});
  pointers.setPoint(0,2,{x:250,y:400});
  pointers.setPoint(0,3,{x:250,y:360});
  pointers.setPoint(0,4,{x:250,y:320});
  pointers.setPoint(1,0,{x:250,y:480});
  pointers.setPoint(1,1,{x:250,y:440});
  pointers.setPoint(1,2,{x:250,y:400});
  pointers.setPoint(1,3,{x:250,y:360});
  pointers.setPoint(1,4,{x:250,y:320});
}
```
UiWindow
UiWindow代表了UI界面上的一个窗口，提供窗口属性获取，窗口拖动、调整窗口大小等能力。

该类提供的所有方法都使用Promise方式作为异步方法，需使用await方式调用。

### getBundleName

```typescript
getBundleName(): Promise<string>
```
获取窗口归属应用的包名信息。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<string> | 以Promise形式返回窗口归属应用的包名信息。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
```
```typescript
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  let name: string = await window.getBundleName();
}
```
### getBounds

```typescript
getBounds(): Promise<Rect>
```
获取窗口的边框信息。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<Rect> | 以Promise形式返回窗口的边框信息。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  let rect = await window.getBounds();
}
```
### getTitle

```typescript
getTitle(): Promise<string>
```
获取窗口的标题信息。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<string> | 以Promise形式返回窗口的标题信息。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  let rect = await window.getTitle();
}
```
### getWindowMode

```typescript
getWindowMode(): Promise<WindowMode>
```
获取窗口的窗口模式信息。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<WindowMode> | 以Promise形式返回窗口的窗口模式信息。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  let mode = await window.getWindowMode();
}
```
### isFocused

```typescript
isFocused(): Promise<boolean>
```
判断窗口是否处于获焦状态。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回窗口对象是否获取获焦状态，true：获焦，false：未获焦。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  let focused = await window.isFocused();
}
```
### isActived

```typescript
isActived(): Promise<boolean>
```
判断窗口是否为用户正在交互窗口，使用Promise异步回调。

从API version 9开始支持，从API version 11开始废弃，建议使用isActive替代。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回窗口对象是否为用户正在交互窗口，true表示是交互窗口，false表示非交互窗口。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  let focused = await window.isActived();
}
```
### focus

```typescript
focus(): Promise<void>
```
让窗口获焦。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  await window.focus();
}
```
### moveTo

```typescript
moveTo(x: number, y: number): Promise<void>
```
将窗口移动到目标点。适用于支持移动的窗口。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| x | number | 是 | 以number的形式传入目标点的横坐标信息，取值大于等于0。 |
| y | number | 是 | 以number的形式传入目标点的纵坐标信息，取值大于等于0。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 17000005 | This operation is not supported. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  await window.moveTo(100, 100);
}
```
### resize

```typescript
resize(wide: number, height: number, direction: ResizeDirection): Promise<void>
```
根据传入的宽、高和调整方向来调整窗口的大小。适用于支持调整大小的窗口。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| wide | number | 是 | 以number的形式传入调整后窗口的宽度。 |
| height | number | 是 | 以number的形式传入调整后窗口的高度。 |
| direction | ResizeDirection | 是 | 以ResizeDirection的形式传入窗口调整的方向。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 17000005 | This operation is not supported. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver, ResizeDirection, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  await window.resize(100, 100, ResizeDirection.LEFT);
}
```
### split

```typescript
split(): Promise<void>
```
将窗口模式切换成分屏模式。适用于支持切换分屏模式的窗口。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 17000005 | This operation is not supported. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  await window.split();
}
```
### maximize

```typescript
maximize(): Promise<void>
```
将窗口最大化。适用于支持窗口最大化操作的窗口。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 17000005 | This operation is not supported. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  await window.maximize();
}
```
### minimize

```typescript
minimize(): Promise<void>
```
将窗口最小化。适用于支持窗口最小化操作的窗口。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 17000005 | This operation is not supported. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  await window.minimize();
}
```
### resume

```typescript
resume(): Promise<void>
```
将窗口恢复到之前的窗口模式。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 17000005 | This operation is not supported. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  await window.resume();
}
```
### close

```typescript
close(): Promise<void>
```
将窗口关闭。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |
| 17000005 | This operation is not supported. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver:Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
  await window.close();
}
```
### isActive

```typescript
isActive(): Promise<boolean>
```
判断窗口是否为用户正在交互窗口。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回窗口对象是否为用户正在交互窗口，true：交互窗口，false：非交互窗口。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000004 | The window or component is invisible or destroyed. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({active: true});
  let focused = await window.isActive();
}
```
UIEventObserver
UI事件监听器。

### once('toastShow')

```typescript
once(type: 'toastShow', callback: Callback<UIElementInfo>): void;
```
开始监听toast控件出现的事件，使用callback的形式返回结果。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| type | string | 是 | 订阅的事件类型，取值为'toastShow'。 |
| callback | Callback<UIElementInfo> | 是 | 事件发生时执行的回调函数。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver, UIElementInfo, UIEventObserver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let observer:  UIEventObserver = await driver.createUIEventObserver()
  let  callback = (UIElementInfo: UIElementInfo)=>{
    console.info(UIElementInfo.bundleName)
    console.info(UIElementInfo.text)
    console.info(UIElementInfo.type)
  }
  observer.once('toastShow', callback)
}
```
### once('dialogShow')

```typescript
once(type: 'dialogShow', callback: Callback<UIElementInfo>): void;
```
开始监听dialog控件出现的事件，使用callback的形式返回结果。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| type | string | 是 | 订阅的事件类型，取值为'dialogShow' |
| callback | Callback<UIElementInfo> | 是 | 事件发生时执行的回调函数 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver, UIElementInfo, UIEventObserver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let observer: UIEventObserver = await driver.createUIEventObserver()
  let  callback = (UIElementInfo: UIElementInfo)=>{
    console.info(UIElementInfo.bundleName)
    console.info(UIElementInfo.text)
    console.info(UIElementInfo.type)
  }
  observer.once('dialogShow', callback)
}
```
By
UiTest框架通过By类提供了丰富的控件特征描述API，用于进行控件筛选来匹配/查找出目标控件。

By提供的API能力具有以下几个特点:

1、支持单属性匹配和多属性组合匹配，例如同时指定目标控件text和id。

2、控件属性支持多种匹配模式。

3、支持控件绝对定位，相对定位，可通过By.isBefore和By.isAfter等API限定邻近控件特征进行辅助定位。

By类提供的所有API均为同步接口，建议使用者通过静态构造器BY来链式创建By对象。

从API version 9开始不再维护，建议使用On。

```typescript
import { BY } from '@kit.TestKit';
BY.text('123').type('Button');
```

### text

```typescript
text(txt: string, pattern?: MatchPattern): By
```
指定目标控件文本属性，支持多种匹配模式，返回By对象自身。

从API version 9开始不再维护，建议使用text。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| txt | string | 是 | 指定控件文本，用于匹配目标控件文本。 |
| pattern | MatchPattern | 否 | 指定的文本匹配模式，默认为EQUALS。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| By | 返回指定目标控件文本属性的By对象。 |

示例：

```typescript
import { BY, By } from '@kit.TestKit';
let by: By = BY.text('123'); // 使用静态构造器BY创建by对象，指定目标控件的text属性。
```

### key

```typescript
key(key: string): By
```
指定目标控件key值属性，返回By对象自身。

从API version 9开始不再维护，建议使用id。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| key | string | 是 | 指定控件的Key值。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| By | 返回指定目标控件key值属性的By对象。 |

示例：

```typescript
import { By, BY } from '@kit.TestKit';
let by: By = BY.key('123'); // 使用静态构造器BY创建by对象，指定目标控件的key值属性。
```

### id

```typescript
id(id: number): By
```
指定目标控件id属性，返回By对象自身。

从API version 9开始废弃。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| id | number | 是 | 指定控件的id值。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| By | 返回指定目标控件id属性的By对象。 |

示例：

```typescript
import { By, BY } from '@kit.TestKit';
let by: By = BY.id(123); // 使用静态构造器BY创建by对象，指定目标控件的id属性。
```

### type

```typescript
type(tp: string): By
```
指定目标控件的控件类型属性，返回By对象自身。

从API version 9开始不再维护，建议使用type。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| tp | string | 是 | 指定控件类型。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| By | 返回指定目标控件的控件类型属性的By对象。 |

示例：

```typescript
import { By, BY } from '@kit.TestKit';
let by: By = BY.type('Button'); // 使用静态构造器BY创建by对象，指定目标控件的控件类型属性。
```

### clickable

```typescript
clickable(b?: boolean): By
```
指定目标控件的可点击状态属性，返回By对象自身。

从API version 9开始不再维护，建议使用clickable。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 指定控件可点击状态，true：可点击，false：不可点击。默认为true。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| By | 返回指定目标控件的可点击状态属性的By对象。 |

示例：

```typescript
import { By, BY } from '@kit.TestKit';
let by: By = BY.clickable(true); // 使用静态构造器BY创建by对象，指定目标控件的可点击状态属性。
```

### scrollable

```typescript
scrollable(b?: boolean): By
```
指定目标控件的可滑动状态属性，返回By对象自身。

从API version 9开始不再维护，建议使用scrollable。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 控件可滑动状态，true：可滑动，false：不可滑动。默认为true。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| By | 返回指定目标控件的可滑动状态属性的By对象。 |

示例：

```typescript
import { By, BY } from '@kit.TestKit';
let by: By = BY.scrollable(true); // 使用静态构造器BY创建by对象，指定目标控件的可滑动状态属性。
```

### enabled

```typescript
enabled(b?: boolean): By
```
指定目标控件的使能状态属性，返回By对象自身。

从API version 9开始不再维护，建议使用enabled。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 指定控件使能状态，true：使能，false：未使能。默认为true。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| By | 返回指定目标控件的使能状态属性的By对象。 |

示例：

```typescript
import { By, BY } from '@kit.TestKit';
let by: By = BY.enabled(true); // 使用静态构造器BY创建by对象，指定目标控件的使能状态属性。
```

### focused

```typescript
focused(b?: boolean): By
```
指定目标控件的获焦状态属性，返回By对象自身。

从API version 9开始不再维护，建议使用focused。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 控件获焦状态，true：获焦，false：未获焦。默认为true。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| By | 返回指定目标控件的获焦状态属性的By对象。 |

示例：

```typescript
import { By, BY } from '@kit.TestKit';
let by: By = BY.focused(true); // 使用静态构造器BY创建by对象，指定目标控件的获焦状态属性。
```

### selected

```typescript
selected(b?: boolean): By
```
指定目标控件的被选中状态属性，返回By对象自身。

从API version 9开始不再维护，建议使用selected。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 指定控件被选中状态，true：被选中，false：未被选中。默认为true。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| By | 返回指定目标控件的被选中状态属性的By对象。 |

示例：

```typescript
import { By, BY } from '@kit.TestKit';
let by: By = BY.selected(true); // 使用静态构造器BY创建by对象，指定目标控件的被选中状态属性。
```

### isBefore

```typescript
isBefore(by: By): By
```
指定目标控件位于给出的特征属性控件之前，返回By对象自身。

从API version 9开始不再维护，建议使用isBefore。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| by | By | 是 | 特征控件的属性。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| By | 返回指定目标控件位于给出的特征属性控件之前的By对象。 |

示例：

```typescript
import { By, BY } from '@kit.TestKit';
```
// 使用静态构造器BY创建by对象，指定目标控件位于给出的特征属性控件之前。
```typescript
let by: By = BY.type('Button').isBefore(BY.text('123')); // 查找text为123之前的第一个Button组件
```

### isAfter

```typescript
isAfter(by: By): By
```
指定目标控件位于给出的特征属性控件之后，返回By对象自身。

从API version 9开始不再维护，建议使用isAfter。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| by | By | 是 | 特征控件的属性。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| By | 返回指定目标控件位于给出的特征属性控件之后的By对象。 |

示例：

```typescript
import { By, BY } from '@kit.TestKit';
```
// 使用静态构造器BY创建by对象，指定目标控件位于给出的特征属性控件之后。
```typescript
let by: By = BY.type('Text').isAfter(BY.text('123')); // 查找 text为123之后的第一个Text组件
```