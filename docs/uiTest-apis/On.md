## On

UiTest框架在API 9中，通过On类提供了丰富的控件特征描述API，用于进行控件筛选来匹配/查找出目标控件。

On提供的API能力具有以下几个特点:

1、支持单属性匹配和多属性组合匹配，例如同时指定目标控件text和id。

2、控件属性支持多种匹配模式。

3、支持控件绝对定位，相对定位，可通过ON.isBefore和ON.isAfter等API限定邻近控件特征进行辅助定位。

On类提供的所有API均为同步接口，建议使用者通过静态构造器ON来链式创建On对象。

```typescript
import { ON } from '@kit.TestKit';
ON.text('123').type('Button');
```

### text

```typescript
text(txt: string, pattern?: MatchPattern): On
```

指定目标控件文本属性，支持多种匹配模式，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| txt | string | 是 | 指定控件文本，用于匹配目标控件文本。 |
| pattern | MatchPattern | 否 | 指定的文本匹配模式，默认为EQUALS。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件文本属性的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.text('123'); // 使用静态构造器ON创建On对象，指定目标控件的text属性。
```

### id

```typescript
id(id: string): On
```
指定目标控件id属性，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| id | string | 是 | 指定控件的id值。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件id属性的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.id('123'); // 使用静态构造器ON创建On对象，指定目标控件的id属性。
```

### type

```typescript
type(tp: string): On
```
指定目标控件的控件类型属性，返回On对象自身。

说明

控件类型是开发者自定义的。同时，可以借助DevEco Testing工具进行查询。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| tp | string | 是 | 指定控件类型。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件的控件类型属性的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.type('Button'); // 使用静态构造器ON创建On对象，指定目标控件的控件类型属性。
```

### clickable

```typescript
clickable(b?: boolean): On
```
指定目标控件的可点击状态属性，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 指定控件可点击状态，true：可点击，false：不可点击。默认为true。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件的可点击状态属性的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types; 2. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.clickable(true); // 使用静态构造器ON创建On对象，指定目标控件的可点击状态属性。
```

### longClickable

```typescript
longClickable(b?: boolean): On
```
指定目标控件的可长按点击状态属性，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 指定控件可长按点击状态，true：可长按点击，false：不可长按点击。默认为true。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件的可长按点击状态属性的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types; 2. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.longClickable(true); // 使用静态构造器ON创建On对象，指定目标控件的可长按点击状态属性。
```

### scrollable

```typescript
scrollable(b?: boolean): On
```
指定目标控件的可滑动状态属性，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 控件可滑动状态，true：可滑动，false：不可滑动。默认为true。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件的可滑动状态属性的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types; 2. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.scrollable(true); // 使用静态构造器ON创建On对象，指定目标控件的可滑动状态属性。
```

### enabled

```typescript
enabled(b?: boolean): On
```
指定目标控件的使能状态属性，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 指定控件使能状态，true：使能，false：未使能。默认为true。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件的使能状态属性的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types; 2. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.enabled(true); // 使用静态构造器ON创建On对象，指定目标控件的使能状态属性。
```

### focused

```typescript
focused(b?: boolean): On
```
指定目标控件的获焦状态属性，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 控件获焦状态，true：获焦，false：未获焦。默认为true。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件的获焦状态属性的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types; 2. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.focused(true); // 使用静态构造器ON创建On对象，指定目标控件的获焦状态属性。
```

### selected

```typescript
selected(b?: boolean): On
```
指定目标控件的被选中状态属性，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 指定控件被选中状态，true：被选中，false：未被选中。默认为true。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件的被选中状态属性的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types; 2. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.selected(true); // 使用静态构造器ON创建On对象，指定目标控件的被选中状态属性。
```

### checked

```typescript
checked(b?: boolean): On
```
指定目标控件的被勾选状态属性，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 指定控件被勾选状态，true：被勾选，false：未被勾选。默认为false。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件的被勾选状态属性的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1. Incorrect parameter types; 2. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.checked(true); // 使用静态构造器ON创建On对象，指定目标控件的被勾选状态属性
```

### checkable

```typescript
checkable(b?: boolean): On
```
指定目标控件能否被勾选状态属性，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| b | boolean | 否 | 指定控件能否被勾选状态，true：能被勾选，false：不能被勾选。默认为false。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件能否被勾选状态属性的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. 1. Incorrect parameter types; 2. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.checkable(true); // 使用静态构造器ON创建On对象，指定目标控件的能否被勾选状态属性。
```

### isBefore

```typescript
isBefore(on: On): On
```
指定目标控件位于给出的特征属性控件之前，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| on | On | 是 | 特征控件的属性要求。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件位于给出的特征属性控件之前的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
```
// 使用静态构造器ON创建On对象，指定目标控件位于给出的特征属性控件之前。
```typescript
let on:On = ON.type('Button').isBefore(ON.text('123'));  // 查找text为123之前的第一个Button组件
```

### isAfter

```typescript
isAfter(on: On): On
```
指定目标控件位于给出的特征属性控件之后，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| on | On | 是 | 特征控件的属性要求。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件位于给出的特征属性控件之后的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
```
// 使用静态构造器ON创建On对象，指定目标控件位于给出的特征属性控件之后。
```typescript
let on:On = ON.type('Text').isAfter(ON.text('123'))  // 查找 text为123之后的第一个Text组件
```

### within

```typescript
within(on: On): On
```
指定目标控件位于给出的特征属性控件之内，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| on | On | 是 | 特征控件的属性要求。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件位于给出的特征属性控件内的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
// 使用静态构造器ON创建On对象，指定目标控件位于给出的特征属性控件之内。
let on:On = ON.text('java').within(ON.type('Scroll'));  // 查找Scroller里面的text为java的子组件
```

### inWindow

```typescript
inWindow(bundleName: string): On;
```
指定目标控件位于给出的应用窗口内，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| bundleName | string | 是 | 应用窗口的包名。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件位于给出的应用窗口内的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.inWindow('com.uitestScene.acts'); // 使用静态构造器ON创建On对象，指定目标控件位于给出的应用窗口内。
```

### description

```typescript
description(val: string, pattern?: MatchPattern): On
```
指定目标控件的描述属性，支持多种匹配模式，返回On对象自身。

参数：

| 参数名 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| val | string | 是 | 控件的描述属性。 |
| pattern | MatchPattern | 否 | 指定的文本匹配模式，默认为EQUALS。 |

返回值：

| 类型 | 说明 |
| ---- | ---- |
| On | 返回指定目标控件description属性的On对象。 |

错误码：

以下错误码的详细介绍请参见通用错误码。

| 错误码ID | 错误信息 |
| ---- | ---- |
| 401 | Parameter error. Possible causes: 1.Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |

示例：

```typescript
import { On, ON } from '@kit.TestKit';
let on:On = ON.description('123'); // 使用静态构造器ON创建On对象，指定目标控件的description属性。
```