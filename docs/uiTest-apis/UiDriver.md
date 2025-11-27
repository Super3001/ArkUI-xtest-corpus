## UiDriver

UiDriver类为uitest测试框架的总入口，提供控件匹配/查找，按键注入，坐标点击/滑动，截图等API。

```typescript
该类提供的方法除UiDriver.create()以外的所有方法都使用Promise方式作为异步方法，需使用await调用。
```
从API version 9开始不再维护，建议使用Driver。

### create

```typescript
static create(): UiDriver
```
静态方法，构造一个UiDriver对象，并返回该对象。

从API version 9开始不再维护，建议使用create。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| UiDriver | 返回构造的UiDriver对象。 |

示例：

```typescript
import { UiDriver } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
}
```
### delayMs

```typescript
delayMs(duration: number): Promise<void>
```
UiDriver对象在给定的时间内延时。

从API version 9开始不再维护，建议使用delayMs。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| duration | number | 是 | 给定的时间。 |

示例：

```typescript
import { UiDriver } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  await driver.delayMs(1000);
}
```
### findComponent

```typescript
findComponent(by: By): Promise<UiComponent>
```
在UiDriver对象中，根据给出的目标控件属性要求查找目标控件。

从API version 9开始不再维护，建议使用findComponent。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| by | By | 是 | 目标控件的属性要求。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<UiComponent> | 以Promise形式返回找到的控件对象。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let button: UiComponent = await driver.findComponent(BY.text('next page'));
}
```
### findComponents

```typescript
findComponents(by: By): Promise<Array<UiComponent>>
```
在UiDriver对象中，根据给出的目标控件属性要求查找出所有匹配控件，以列表保存。

从API version 9开始不再维护，建议使用findComponents。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| by | By | 是 | 目标控件的属性要求。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<Array<UiComponent>> | 以Promise形式返回找到的控件对象的列表。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let buttonList: Array<UiComponent> = await driver.findComponents(BY.text('next page'));
}
```
### assertComponentExist

```typescript
assertComponentExist(by: By): Promise<void>
```
断言API，用于断言当前界面存在满足给出的目标控件属性的控件; 如果控件不存在，该API将抛出JS异常，使当前测试用例失败。

从API version 9开始不再维护，建议使用assertComponentExist。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| by | By | 是 | 目标控件的属性要求。 |

错误码：

以下错误码的详细介绍请参见uitest测试框架错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | if the input parameters are invalid. |
| 17000002 | if the async function was not called with await. |
| 17000003 | if the assertion failed. |

示例：

```typescript
import { UiDriver, BY } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  await driver.assertComponentExist(BY.text('next page'));
}
```
### pressBack

```typescript
pressBack(): Promise<void>
```
UiDriver对象进行点击BACK键的操作。

从API version 9开始不再维护，建议使用pressBack。

示例：

```typescript
import { UiDriver } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  await driver.pressBack();
}
```
### triggerKey

```typescript
triggerKey(keyCode: number): Promise<void>
```
UiDriver对象采取如下操作：通过key值找到对应键并点击。

从API version 9开始不再维护，建议使用triggerKey。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| keyCode | number | 是 | 指定的key值。 |

示例：

```typescript
import { Driver, UiDriver } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  await driver.triggerKey(123);
}
```
### click

```typescript
click(x: number, y: number): Promise<void>
```

UiDriver对象采取如下操作：在目标坐标点单击。

从API version 9开始不再维护，建议使用click。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| x | number | 是 | 以number的形式传入目标点的横坐标信息。 |
| y | number | 是 | 以number的形式传入目标点的纵坐标信息。 |

示例：

```typescript
import { UiDriver } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  await driver.click(100,100);
}
```
### doubleClick

```typescript
doubleClick(x: number, y: number): Promise<void>
```
UiDriver对象采取如下操作：在目标坐标点双击。

从API version 9开始不再维护，建议使用doubleClick。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| x | number | 是 | 以number的形式传入目标点的横坐标信息。 |
| y | number | 是 | 以number的形式传入目标点的纵坐标信息。 |

示例：

```typescript
import { UiDriver } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  await driver.doubleClick(100,100);
}
```
### longClick

```typescript
longClick(x: number, y: number): Promise<void>
```
UiDriver对象采取如下操作：在目标坐标点长按下鼠标左键。

从API version 9开始不再维护，建议使用longClick。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| x | number | 是 | 以number的形式传入目标点的横坐标信息。 |
| y | number | 是 | 以number的形式传入目标点的纵坐标信息。 |

示例：

```typescript
import { UiDriver } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  await driver.longClick(100,100);
}
```
### swipe

```typescript
swipe(startx: number, starty: number, endx: number, endy: number): Promise<void>
```
UiDriver对象采取如下操作：从给出的起始坐标点滑向给出的目的坐标点。

从API version 9开始不再维护，建议使用swipe。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| startx | number | 是 | 以number的形式传入起始点的横坐标信息。 |
| starty | number | 是 | 以number的形式传入起始点的纵坐标信息。 |
| endx | number | 是 | 以number的形式传入目的点的横坐标信息。 |
| endy | number | 是 | 以number的形式传入目的点的纵坐标信息。 |

示例：

```typescript
import { UiDriver } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  await driver.swipe(100,100,200,200);
}
```
### screenCap

```typescript
screenCap(savePath: string): Promise<boolean>
```
UiDriver对象采取如下操作：捕获当前屏幕，并保存为PNG格式的图片至给出的保存路径中。

从API version 9开始不再维护，建议使用screenCap。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| savePath | string | 是 | 文件保存路径。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回截图操作是否成功完成。成功完成为true。 |

示例：

```typescript
import { UiDriver } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  await driver.screenCap('/data/storage/el2/base/cache/1.png');
}
```