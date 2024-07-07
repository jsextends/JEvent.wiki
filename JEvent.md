## JEvent 实现

### 属性

| 属性名 | 属性类型 | 默认值 | 描述 | 
| - | - | - | - | 
| bubbles | Boolean | false | 表明当前事件是否会向DOM树上层元素冒泡 |
| cancelable | Boolean | false | 表示该事件能否被取消 | 
| currentTarget | JEventTarget| - | 标识是当事件沿着DOM触发时事件的当前目标|
| defaultPrevented | Boolean | false | 表明当前事件是否调用了preventDefault()方法 |
| eventPhase| Number| 0 | 表示事件流当前处于哪一个阶段 |
| target| JEventTarget| - | 生成事件的对象 |
| timeStamp| Number| Date.now() | 事件的创建时间 |
| propagationStopped|Boolean | false | 返回事件是否允许捕获或者冒泡|
| immediatePropagationStopped|Boolean | false | 返回是否阻止事件冒泡并且阻止相同事件的其他侦听器被调用|

### 构造函数

```
/**
 * 构造方法
 * @param { String } type 表示所创建事件的名称
 * @param { EventInit } eventInit
 * eventInit { bubbles: false, cancelable: false, composed: false}
 */
 new JEvent("type")
```
### 方法

```
/**
 * 如果事件的默认行为可以被取消则取消 并设置defaultPrevented为true
 * @methods preventDefault
 **/
```

```
/**
 * 阻止捕获和冒泡阶段中当前事件的进一步传播。
 * @methods stopPropagation
 **/
```

```
/**
 * 设置阻止事件被其他侦听器被调用并且设置事件不允许被捕获或者冒泡
 * @methods stopImmediatePropagation
 **/
```

```
/**
 * @return {String}
 * @methods toString
 **/
```