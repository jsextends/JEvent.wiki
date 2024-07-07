## JErrorEvent 

### 继承自 JEvent

### 属性

| 属性名 | 属性类型 | 默认值 | 描述 | 
| - | - | - | - |
| title | String | - | 错误标题 |
| message| String | - | 错误信息 |
| data | Any | - | 其他可能需要的数据 可能和错误有关可能和错误无关 |

### 构造函数
```
/**
 * 构造函数
 * @param title {string}
 * @param message {string}
 * @param data {object}
 */
new JErrorEvent(title, message = null, data = null)
```

```
/**
 * @methods toString
 * @return { String }
 */
```

### 事件监听的类型统一为JError

