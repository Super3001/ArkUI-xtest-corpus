## UiComponent

UiTest中，UiComponent类代表了UI界面上的一个控件，提供控件属性获取，控件点击，滑动查找，文本注入等API。

该类提供的所有方法都使用Promise方式作为异步方法，需使用await调用。

从API version 9开始不再维护，建议使用Component。

### click

```typescript
click(): Promise<void>
```
控件对象进行点击操作。

从API version 9开始不再维护，建议使用click。

示例：

```typescript
import { UiDriver, BY, Driver, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let button: UiComponent = await driver.findComponent(BY.type('Button'));
  await button.click();
}
```
### doubleClick

```typescript
doubleClick(): Promise<void>
```
控件对象进行双击操作。

从API version 9开始不再维护，建议使用doubleClick。

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let button: UiComponent = await driver.findComponent(BY.type('Button'));
  await button.doubleClick();
}
```
### longClick

```typescript
longClick(): Promise<void>
```
控件对象进行长按操作。

从API version 9开始不再维护，建议使用longClick。

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let button: UiComponent = await driver.findComponent(BY.type('Button'));
  await button.longClick();
}
```
### getId

```typescript
getId(): Promise<number>
```
获取控件对象的id值。

从API version 9开始不再维护，被废弃。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<number> | 以Promise形式返回的控件的id值。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let button: UiComponent = await driver.findComponent(BY.type('Button'));
  let id = await button.getId();
}
```
### getKey

```typescript
getKey(): Promise<string>
```
获取控件对象的key值。

从API version 9开始不再维护，建议使用getId

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<string> | 以Promise形式返回控件的key值。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let button: UiComponent = await driver.findComponent(BY.type('Button'));
  let str_key = await button.getKey();
}
```
### getText

```typescript
getText(): Promise<string>
```
获取控件对象的文本信息。

从API version 9开始不再维护，建议使用getText。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<string> | 以Promise形式返回控件的文本信息。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let button: UiComponent = await driver.findComponent(BY.type('Button'));
  let text = await button.getText();
}
```
### getType

```typescript
getType(): Promise<string>
```
获取控件对象的控件类型。

从API version 9开始不再维护，建议使用getType。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<string> | 以Promise形式返回控件的类型。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let button: UiComponent = await driver.findComponent(BY.type('Button'));
  let type = await button.getType();
}
```
### isClickable

```typescript
isClickable(): Promise<boolean>
```
获取控件对象可点击状态。

从API version 9开始不再维护，建议使用isClickable。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件对象可点击状态，true：可点击，false：不可点击。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let button: UiComponent = await driver.findComponent(BY.type('Button'));
  if(await button.isClickable()) {
    console.info('This button can be Clicked');
  } else {
    console.info('This button can not be Clicked');
  }
}
```
### isScrollable

```typescript
isScrollable(): Promise<boolean>
```
获取控件对象可滑动状态。

从API version 9开始不再维护，建议使用isScrollable。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件对象可滑动状态，true：可滑动，false：不可滑动。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let scrollBar: UiComponent = await driver.findComponent(BY.scrollable(true));
  if(await scrollBar.isScrollable()) {
    console.info('This scrollBar can be operated');
  } else {
    console.info('This scrollBar can not be operated');
  }
}
```

### isEnabled

```typescript
isEnabled(): Promise<boolean>
```
获取控件使能状态。

从API version 9开始不再维护，建议使用isEnabled。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件使能状态，true：使能，false：未使能。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let button: UiComponent = await driver.findComponent(BY.type('Button'));
  if(await button.isEnabled()) {
    console.info('This button can be operated');
  } else {
    console.info('This button can not be operated');
  }
}
```

### isFocused

```typescript
isFocused(): Promise<boolean>
```
判断控件对象是否获焦。

从API version 9开始不再维护，建议使用isFocused。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件对象是否获焦，true：获焦，false：未获焦。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let button: UiComponent = await driver.findComponent(BY.type('Button'));
  if(await button.isFocused()) {
    console.info('This button is focused');
  } else {
    console.info('This button is not focused');
  }
}
```

### isSelected

```typescript
isSelected(): Promise<boolean>
```
获取控件对象被选中状态。

从API version 9开始不再维护，建议使用isSelected。

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<boolean> | 以Promise形式返回控件对象被选中的状态，true：被选中，false：未被选中。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let button: UiComponent = await driver.findComponent(BY.type('Button'));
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

从API version 9开始不再维护，建议使用inputText。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| text | string | 是 | 输入的文本信息。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let text: UiComponent = await driver.findComponent(BY.text('hello world'));
  await text.inputText('123');
}
```
### scrollSearch

```typescript
scrollSearch(by: By): Promise<UiComponent>
```
在控件上滑动查找目标控件(适用于List等支持滑动的控件)。

从API version 9开始不再维护，建议使用scrollSearch。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| by | By | 是 | 目标控件的属性要求。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| Promise<UiComponent> | 以Promise形式返回找到的目标控件对象。 |

示例：

```typescript
import { UiDriver, BY, UiComponent } from '@kit.TestKit';
async function demo() {
  let driver: UiDriver = UiDriver.create();
  let scrollBar: UiComponent = await driver.findComponent(BY.type('Scroll'));
  let button = await scrollBar.scrollSearch(BY.text('next page'));
}
```