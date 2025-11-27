## Driver

Driver类为uitest测试框架的总入口，提供控件匹配/查找，按键注入，坐标点击/滑动，截图等能力。

```typescript
该类提供的方法除Driver.create()以外的所有方法都使用Promise方式作为异步方法，需使用await方式调用。
```
### create

```typescript
static create(): Driver
```
静态方法，构造一个Driver对象，并返回该对象。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Driver | 返回构造的Driver对象。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000001 | Initialization failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
}
```
### delayMs

```typescript
delayMs(duration: number): Promise<void>
```
Driver对象在给定的时间内延时。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| duration | number | 是 | 给定的时间，单位：ms，取值大于等于0。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.delayMs(1000);
}
```
### findComponent

```typescript
findComponent(on: On): Promise<Component>
```
在Driver对象中，根据给出的目标控件属性要求查找目标控件。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| on | On | 是 | 目标控件的属性要求。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<Component> | 以Promise形式返回找到的控件对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.findComponent(ON.text('next page'));
}
```
### findComponents

```typescript
findComponents(on: On): Promise<Array<Component>>
```
在Driver对象中，根据给出的目标控件属性要求查找出所有匹配控件，以列表保存。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| on | On | 是 | 目标控件的属性要求。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<Array<Component>> | 以Promise形式返回找到的控件对象的列表。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let buttonList: Array<Component> = await driver.findComponents(ON.text('next page'));
}
```
### findWindow

```typescript
findWindow(filter: WindowFilter): Promise<UiWindow>
```
通过指定窗口的属性来查找目标窗口。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| filter | WindowFilter | 是 | 目标窗口的属性。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<UiWindow> | 以Promise形式返回找到的目标窗口对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver, UiWindow } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let window: UiWindow = await driver.findWindow({actived: true});
}
```
### waitForComponent

```typescript
waitForComponent(on: On, time: number): Promise<Component>
```
在Driver对象中，在用户给定的时间内，持续查找满足控件属性要求的目标控件。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| on | On | 是 | 目标控件的属性要求。 |
| time | number | 是 | 查找目标控件的持续时间。单位ms，取值大于等于0。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<Component> | 以Promise形式返回找到的控件对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let button: Component = await driver.waitForComponent(ON.text('next page'),500);
}
```
### assertComponentExist

```typescript
assertComponentExist(on: On): Promise<void>
```
断言API，用于断言当前界面是否存在满足给出的目标属性的控件。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| on | On | 是 | 目标控件的属性要求。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 17000003 | Assertion failed. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.assertComponentExist(ON.text('next page'));
}
```
### pressBack

```typescript
pressBack(): Promise<void>
```
Driver对象进行点击BACK键的操作。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.pressBack();
}
```
### triggerKey

```typescript
triggerKey(keyCode: number): Promise<void>
```
Driver对象采取如下操作：传入key值实现模拟点击对应按键的效果。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| keyCode | number | 是 | 指定的key值。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.triggerKey(123);
}
```
### triggerCombineKeys

```typescript
triggerCombineKeys(key0: number, key1: number, key2?: number): Promise<void>
```
Driver对象通过给定的key值，找到对应组合键并点击。例如，Key值为(2072, 2019)时，Driver对象找到key值对应的组合键并点击，如ctrl+c。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| key0 | number | 是 | 指定的第一个key值。 |
| key1 | number | 是 | 指定的第二个key值。 |
| key2 | number | 否 | 指定的第三个key值。默认值为0。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.triggerCombineKeys(2072, 2047, 2035);
}
```
### click

```typescript
click(x: number, y: number): Promise<void>
```
Driver对象采取如下操作：在目标坐标点单击。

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
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.click(100,100);
}
```
### doubleClick

```typescript
doubleClick(x: number, y: number): Promise<void>
```
Driver对象采取如下操作：在目标坐标点双击。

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
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.doubleClick(100,100);
}
```
### longClick

```typescript
longClick(x: number, y: number): Promise<void>
```
Driver对象采取如下操作：在目标坐标点长按。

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
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.longClick(100,100);
}
```
### swipe

```typescript
swipe(startx: number, starty: number, endx: number, endy: number, speed?: number): Promise<void>
```
Driver对象采取如下操作：从起始坐标点滑向目的坐标点。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| startx | number | 是 | 以number的形式传入起始点的横坐标信息，取值大于等于0。 |
| starty | number | 是 | 以number的形式传入起始点的纵坐标信息，取值大于等于0。 |
| endx | number | 是 | 以number的形式传入目的点的横坐标信息，取值大于等于0。 |
| endy | number | 是 | 以number的形式传入目的点的纵坐标信息，取值大于等于0。 |
| speed | number | 否 | 滑动速率，范围：200-40000，不在范围内设为默认值为600，单位：像素点/秒。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.swipe(100,100,200,200,600);
}
```
### drag

```typescript
drag(startx: number, starty: number, endx: number, endy: number, speed?: number): Promise<void>
```
Driver对象采取如下操作：从起始坐标点拖拽至目的坐标点。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| startx | number | 是 | 以number的形式传入起始点的横坐标信息，取值大于等于0。 |
| starty | number | 是 | 以number的形式传入起始点的纵坐标信息，取值大于等于0。 |
| endx | number | 是 | 以number的形式传入目的点的横坐标信息，取值大于等于0。 |
| endy | number | 是 | 以number的形式传入目的点的纵坐标信息，取值大于等于0。 |
| speed | number | 否 | 滑动速率，范围：200-40000，不在范围内设为默认值为600，单位：像素点/秒。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.drag(100,100,200,200,600);
}
```
### screenCap

```typescript
screenCap(savePath: string): Promise<boolean>
```
Driver对象采取如下操作：捕获当前屏幕，并保存为PNG格式的图片至给出的保存路径中。适用于支持截屏的场景。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| savePath | string | 是 | 文件保存路径。路径需为当前应用的沙箱路径。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回截图操作是否成功完成。成功完成为true。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.screenCap('/data/storage/el2/base/cache/1.png');
}
```
### setDisplayRotation

```typescript
setDisplayRotation(rotation: DisplayRotation): Promise<void>
```
将当前场景的显示方向设置为指定的显示方向。适用于可旋转的应用场景。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| rotation | DisplayRotation | 是 | 设备的显示方向。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver, DisplayRotation } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.setDisplayRotation(DisplayRotation.ROTATION_180);
}
```
### getDisplayRotation

```typescript
getDisplayRotation(): Promise<DisplayRotation>
```
获取当前设备的屏幕显示方向。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<DisplayRotation> | 以Promise的形式返回当前设备的显示方向。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |

示例：

```typescript
import { DisplayRotation, Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let rotation: DisplayRotation = await driver.getDisplayRotation();
}
```
### setDisplayRotationEnabled

```typescript
setDisplayRotationEnabled(enabled: boolean): Promise<void>
```
启用/禁用设备旋转屏幕的功能。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| enabled | boolean | 是 | 能否旋转屏幕的标识，true：可以旋转，false：不可以旋转。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.setDisplayRotationEnabled(false);
}
```
### getDisplaySize

```typescript
getDisplaySize(): Promise<Point>
```
获取当前设备的屏幕大小。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<Point> | 以Promise的形式返回当前设备的屏幕大小。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |

示例：

```typescript
import { Driver, } from '@kit.TestKit';
```
```typescript
async function demo() {
  let driver: Driver = Driver.create();
  let size = await driver.getDisplaySize();
}
```
### getDisplayDensity

```typescript
getDisplayDensity(): Promise<Point>
```
获取当前设备屏幕的分辨率。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<Point> | 以Promise的形式返回当前设备屏幕的分辨率。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let density = await driver.getDisplayDensity();
}
```
### wakeUpDisplay

```typescript
wakeUpDisplay(): Promise<void>
```
唤醒当前设备即设备亮屏。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.wakeUpDisplay();
}
```
### pressHome

```typescript
pressHome(): Promise<void>
```
设备返回到桌面。

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.pressHome();
}
```
### waitForIdle

```typescript
waitForIdle(idleTime: number, timeout: number): Promise<boolean>
```
判断当前界面的所有控件是否已经空闲。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| idleTime | number | 是 | 空闲时间的阈值。在这个时间段控件不发生变化，视为该控件空闲，单位：毫秒，取值大于等于0。 |
| timeout | number | 是 | 等待空闲的最大时间，单位：毫秒，取值大于等于0。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise的形式返回当前界面的所有控件是否已经空闲。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let idled:boolean = await driver.waitForIdle(4000,5000);
}
```
### fling

```typescript
fling(from: Point, to: Point, stepLen: number, speed: number): Promise<void>
```
模拟手指滑动后脱离屏幕的快速滑动操作。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| from | Point | 是 | 手指接触屏幕的起始点坐标。 |
| to | Point | 是 | 手指离开屏幕时的坐标点。 |
| stepLen | number | 是 | 间隔距离，单位：像素点。 |
| speed | number | 是 | 滑动速率，范围：200-40000，不在范围内设为默认值为600，单位：像素点/秒。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.fling({x: 500, y: 480},{x: 450, y: 480},5,600);
}
```
### injectMultiPointerAction

```typescript
injectMultiPointerAction(pointers: PointerMatrix, speed?: number): Promise<boolean>
```
向设备注入多指操作。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| pointers | PointerMatrix | 是 | 滑动轨迹，包括操作手指个数和滑动坐标序列。 |
| speed | number | 否 | 滑动速率，范围：200-40000，不在范围内设为默认值为600，单位：像素点/秒。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise的形式返回操作是否成功完成。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver, PointerMatrix } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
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
  await driver.injectMultiPointerAction(pointers);
}
```
### fling

```typescript
fling(direction: UiDirection, speed: number): Promise<void>;
```
指定方向和速度，模拟手指滑动后脱离屏幕的快速滑动操作。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| direction | UiDirection | 是 | 进行抛滑的方向。 |
| speed | number | 是 | 滑动速率，范围：200-40000，不在范围内设为默认值为600，单位：像素点/秒。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver, UiDirection } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.fling(UiDirection.DOWN, 10000);
}
```
### screenCapture

```typescript
screenCapture(savePath: string, rect?: Rect): Promise<boolean>;
```
捕获当前屏幕的指定区域，并保存为PNG格式的图片至给出的保存路径中。适用于支持截屏的场景。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| savePath | string | 是 | 文件保存路径。路径需为当前应用的沙箱路径。 |
| rect | Rect | 否 | 截图区域，默认为全屏。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回截图操作是否成功完成。成功完成为true。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.screenCapture('/data/storage/el2/base/cache/1.png', {left: 0, top: 0, right: 100, bottom: 100});
}
```
### mouseClick

```typescript
mouseClick(p: Point, btnId: MouseButton, key1?: number, key2?: number): Promise<void>;
```
在指定坐标点注入鼠标点击动作，支持同时按下对应键盘组合键。例如，Key值为2072时，按下ctrl并进行鼠标点击动作。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| p | Point | 是 | 鼠标点击的坐标。 |
| btnId | MouseButton | 是 | 按下的鼠标按钮。 |
| key1 | number | 否 | 指定的第一个key值。默认值为0。 |
| key2 | number | 否 | 指定的第二个key值。默认值为0。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver,MouseButton } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.mouseClick({x:248, y:194}, MouseButton.MOUSE_BUTTON_LEFT, 2072);
}
```
### mouseScroll

```typescript
mouseScroll(p: Point, down: boolean, d: number, key1?: number, key2?: number): Promise<void>;
```
在指定坐标点注入鼠标滚轮滑动动作，支持同时按下对应键盘组合键。例如，Key值为2072时，按下ctrl并进行鼠标滚轮滑动动作。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| p | Point | 是 | 鼠标点击的坐标。 |
| down | boolean | 是 | 滚轮滑动方向是否向下，true表示向下滑动，false表示向上滚动。 |
| d | number | 是 | 鼠标滚轮滚动的格数，每格对应目标点位移120个像素点。 |
| key1 | number | 否 | 指定的第一个key值。默认值为0。 |
| key2 | number | 否 | 指定的第二个key值。默认值为0。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.mouseScroll({x:360, y:640}, true, 30, 2072)
}
```
### mouseMoveTo

```typescript
mouseMoveTo(p: Point): Promise<void>;
```
将鼠标光标移到目标点。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| p | Point | 是 | 目标点的坐标。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.mouseMoveTo({x:100, y:100})
}
```
### createUIEventObserver

```typescript
createUIEventObserver(): UIEventObserver;
```
创建一个UI事件监听器。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| UIEventObserver | 返回找到的目标窗口对象。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |

示例：

```typescript
import { Driver, UIEventObserver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  let observer: UIEventObserver = await driver.createUIEventObserver()
}
```
### mouseScroll

```typescript
mouseScroll(p: Point, down: boolean, d: number, key1?: number, key2?: number, speed?: number): Promise<void>
```
在指定坐标点注入鼠标滚轮滑动动作，支持同时按下对应键盘组合键并且指定滑动速度。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| p | Point | 是 | 鼠标点击的坐标。 |
| down | boolean | 是 | 滚轮滑动方向是否向下，true表示向下滑动，false表示向上滚动。 |
| d | number | 是 | 鼠标滚轮滚动的格数，每格对应目标点位移120个像素点。 |
| key1 | number | 否 | 指定的第一个key值。默认值为0。 |
| key2 | number | 否 | 指定的第二个key值。默认值为0。 |
| speed | number | 否 | 鼠标滚轮滚动的速度，范围：1-500，不在范围内设为默认值为20，单位：格/秒。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.mouseScroll({x:360, y:640}, true, 30, 2072,20)
}
```
### mouseDoubleClick

```typescript
mouseDoubleClick(p: Point, btnId: MouseButton, key1?: number, key2?: number): Promise<void>
```
在指定坐标点注入鼠标双击动作，支持同时按下对应键盘组合键。例如，Key值为2072时，按下ctrl并进行鼠标双击动作。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| p | Point | 是 | 鼠标双击的坐标。 |
| btnId | MouseButton | 是 | 按下的鼠标按钮。 |
| key1 | number | 否 | 指定的第一个key值。默认值为0。 |
| key2 | number | 否 | 指定的第二个key值。默认值为0。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver,MouseButton } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.mouseDoubleClick({x:248, y:194}, MouseButton.MOUSE_BUTTON_LEFT, 2072);
}
```
### mouseLongClick

```typescript
mouseLongClick(p: Point, btnId: MouseButton, key1?: number, key2?: number): Promise<void>
```
在指定坐标点注入鼠标长按动作，支持同时按下对应键盘组合键。例如，Key值为2072时，按下ctrl并进行鼠标长按动作。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| p | Point | 是 | 鼠标长按的坐标。 |
| btnId | MouseButton | 是 | 按下的鼠标按钮。 |
| key1 | number | 否 | 指定的第一个key值。默认值为0。 |
| key2 | number | 否 | 指定的第二个key值。默认值为0。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver,MouseButton } from '@kit.TestKit';
async function demo() {
  let driver:Driver = Driver.create();
  await driver.mouseLongClick({x:248, y:194}, MouseButton.MOUSE_BUTTON_LEFT, 2072);
}
```
### mouseMoveWithTrack

```typescript
mouseMoveWithTrack(from: Point, to: Point, speed?: number): Promise<void>
```
鼠标从起始坐标点滑向终点坐标点。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| from | Point | 是 | 起始点坐标。 |
| to | Point | 是 | 终点坐标。 |
| speed | number | 否 | 滑动速率，范围：200-40000，不在范围内设为默认值为600，单位：像素点/秒。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.mouseMoveWithTrack({x:100, y:100},{x:200, y:200},600);
}
```
### mouseDrag

```typescript
mouseDrag(from: Point, to: Point, speed?: number): Promise<void>
```
鼠标按住鼠标左键从起始坐标点拖拽至终点坐标点。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| from | Point | 是 | 起始点坐标。 |
| to | Point | 是 | 终点坐标。 |
| speed | number | 否 | 滑动速率，范围：200-40000，不在范围内设为默认值为600，单位：像素点/秒。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Driver } from '@kit.TestKit';
async function demo() {
  let driver: Driver = Driver.create();
  await driver.mouseDrag({x:100, y:100},{x:200, y:200},600);
}
```
### inputText

```typescript
inputText(p: Point, text: string): Promise<void>
```
在指定坐标点输入文本。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| p | Point | 是 | 输入文本的坐标点。 |
| text | string | 是 | 输入的文本信息，当前支持英文、中文和特殊字符。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 17000002 | The async function is not called with await. |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { Component, Driver, ON } from '@kit.TestKit';
async function demo() {
  let driver:Driver = Driver.create();
  let text: Component = await driver.findComponent(ON.type('TextInput'));
  let point = await text.getBoundsCenter();
  await driver.inputText(point, '123');
}
```