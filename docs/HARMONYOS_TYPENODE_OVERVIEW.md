# 鸿蒙 TypeNode 概述 / HarmonyOS TypeNode Overview

## 简介 / Introduction

TypeNode 是鸿蒙 ArkUI 框架中的核心概念之一，用于表示 UI 组件树中的节点类型。它是构建声明式 UI 的基础组成部分，类似于 Android Jetpack Compose 中的 Composable 概念。

TypeNode is one of the core concepts in the HarmonyOS ArkUI framework, representing node types in the UI component tree. It is a fundamental building block for declarative UI construction, similar to the Composable concept in Android Jetpack Compose.

## 核心概念 / Core Concepts

### 1. TypeNode 定义

TypeNode 是 ArkUI 框架中用于描述 UI 节点类型的抽象概念。每个 TypeNode 代表：
- **组件类型**：如 Text、Image、Column、Row 等
- **节点属性**：包括样式、布局参数、事件处理器等
- **子节点关系**：在组件树中的父子关系

TypeNode is an abstract concept in the ArkUI framework used to describe UI node types. Each TypeNode represents:
- **Component Type**: Such as Text, Image, Column, Row, etc.
- **Node Attributes**: Including styles, layout parameters, event handlers, etc.
- **Child Node Relationships**: Parent-child relationships in the component tree

### 2. 与 Compose 的对比 / Comparison with Compose

| 特性 Feature | 鸿蒙 TypeNode | Jetpack Compose |
|-------------|---------------|-----------------|
| 声明式 UI | ✓ | ✓ |
| 类型系统 | TypeNode | Composable |
| 组件树 | TypeNode Tree | Composition |
| 状态管理 | @State, @Link, @Prop | remember, mutableStateOf |
| 布局系统 | Flex, Stack, Grid | Column, Row, Box, LazyColumn |
| 更新机制 | 增量更新 | 重组 (Recomposition) |

## TypeNode 的分类 / TypeNode Classification

### 1. 基础组件 TypeNode / Basic Component TypeNodes

```typescript
// Text TypeNode - 文本组件
Text('Hello HarmonyOS')
  .fontSize(20)
  .fontColor(Color.Black)

// Image TypeNode - 图片组件  
Image($r('app.media.icon'))
  .width(100)
  .height(100)

// Button TypeNode - 按钮组件
Button('Click Me')
  .onClick(() => {
    console.log('Button clicked')
  })
```

### 2. 容器组件 TypeNode / Container Component TypeNodes

```typescript
// Column TypeNode - 纵向容器
Column() {
  Text('Item 1')
  Text('Item 2')
  Text('Item 3')
}
.width('100%')
.padding(10)

// Row TypeNode - 横向容器
Row() {
  Text('Left')
  Text('Center')
  Text('Right')
}
.justifyContent(FlexAlign.SpaceBetween)

// Stack TypeNode - 堆叠容器
Stack() {
  Image($r('app.media.background'))
  Text('Overlay Text')
}
.alignContent(Alignment.Center)
```

### 3. 自定义 TypeNode / Custom TypeNodes

```typescript
@Component
struct CustomCard {
  @State title: string = ''
  @State content: string = ''
  
  build() {
    Column() {
      Text(this.title)
        .fontSize(18)
        .fontWeight(FontWeight.Bold)
      
      Text(this.content)
        .fontSize(14)
        .margin({ top: 8 })
    }
    .padding(16)
    .backgroundColor(Color.White)
    .borderRadius(8)
  }
}
```

## TypeNode 的生命周期 / TypeNode Lifecycle

### 生命周期回调 / Lifecycle Callbacks

1. **aboutToAppear()**: TypeNode 即将挂载时调用
2. **onPageShow()**: 页面显示时调用
3. **onPageHide()**: 页面隐藏时调用
4. **aboutToDisappear()**: TypeNode 即将卸载时调用

```typescript
@Component
struct LifecycleExample {
  aboutToAppear() {
    console.log('Component is about to appear')
    // 初始化操作
  }
  
  onPageShow() {
    console.log('Page is shown')
    // 页面显示时的操作
  }
  
  onPageHide() {
    console.log('Page is hidden')
    // 页面隐藏时的操作
  }
  
  aboutToDisappear() {
    console.log('Component is about to disappear')
    // 清理操作
  }
  
  build() {
    Column() {
      Text('Lifecycle Demo')
    }
  }
}
```

## TypeNode 的属性系统 / TypeNode Attribute System

### 1. 通用属性 / Universal Attributes

所有 TypeNode 都支持的属性：

```typescript
Component()
  .width(100)                    // 宽度
  .height(100)                   // 高度
  .backgroundColor(Color.Blue)   // 背景色
  .opacity(0.8)                  // 透明度
  .margin(10)                    // 外边距
  .padding(10)                   // 内边距
  .border({ width: 1 })          // 边框
  .borderRadius(8)               // 圆角
  .visibility(Visibility.Visible) // 可见性
```

### 2. 特定属性 / Specific Attributes

每个 TypeNode 类型有其特定的属性：

```typescript
// Text 特定属性
Text('Example')
  .fontSize(16)
  .fontWeight(FontWeight.Bold)
  .fontColor(Color.Black)
  .textAlign(TextAlign.Center)
  .maxLines(2)
  .textOverflow({ overflow: TextOverflow.Ellipsis })

// Image 特定属性
Image($r('app.media.icon'))
  .objectFit(ImageFit.Cover)
  .interpolation(ImageInterpolation.High)
  .sourceSize({ width: 100, height: 100 })
```

## TypeNode 的状态管理 / TypeNode State Management

### 1. @State - 组件内部状态

```typescript
@Component
struct CounterExample {
  @State count: number = 0
  
  build() {
    Column() {
      Text(`Count: ${this.count}`)
      
      Button('Increment')
        .onClick(() => {
          this.count++  // 触发 UI 更新
        })
    }
  }
}
```

### 2. @Prop - 单向数据传递

```typescript
@Component
struct ChildComponent {
  @Prop message: string
  
  build() {
    Text(this.message)
  }
}

@Component
struct ParentComponent {
  @State parentMessage: string = 'Hello from parent'
  
  build() {
    ChildComponent({ message: this.parentMessage })
  }
}
```

### 3. @Link - 双向数据绑定

```typescript
@Component
struct ChildWithLink {
  @Link value: number
  
  build() {
    Button(`Value: ${this.value}`)
      .onClick(() => {
        this.value++  // 修改会同步到父组件
      })
  }
}

@Component
struct ParentWithLink {
  @State sharedValue: number = 0
  
  build() {
    Column() {
      Text(`Parent value: ${this.sharedValue}`)
      ChildWithLink({ value: $sharedValue })
    }
  }
}
```

### 4. @Provide 和 @Consume - 跨层级状态共享

```typescript
@Entry
@Component
struct GrandParent {
  @Provide theme: string = 'light'
  
  build() {
    Column() {
      Parent()
    }
  }
}

@Component
struct Parent {
  build() {
    Column() {
      Child()
    }
  }
}

@Component
struct Child {
  @Consume theme: string
  
  build() {
    Text(`Current theme: ${this.theme}`)
  }
}
```

## TypeNode 的性能优化 / TypeNode Performance Optimization

### 1. 条件渲染优化

```typescript
// 使用 if-else 进行条件渲染
@State isVisible: boolean = true

if (this.isVisible) {
  Text('Visible content')
}

// 使用三元操作符
Text(this.isVisible ? 'Visible' : 'Hidden')
```

### 2. 列表渲染优化

```typescript
@State items: string[] = ['Item 1', 'Item 2', 'Item 3']

// 使用 ForEach 进行列表渲染
List() {
  ForEach(this.items, (item: string, index: number) => {
    ListItem() {
      Text(item)
    }
  }, (item: string) => item) // 提供唯一 key
}
```

### 3. LazyForEach - 延迟加载

```typescript
class BasicDataSource implements IDataSource {
  private listeners: DataChangeListener[] = []
  
  public totalCount(): number {
    return 0
  }
  
  public getData(index: number): any {
    return undefined
  }
  
  registerDataChangeListener(listener: DataChangeListener): void {
    if (this.listeners.indexOf(listener) < 0) {
      this.listeners.push(listener)
    }
  }
  
  unregisterDataChangeListener(listener: DataChangeListener): void {
    const pos = this.listeners.indexOf(listener)
    if (pos >= 0) {
      this.listeners.splice(pos, 1)
    }
  }
}

// 使用 LazyForEach 实现虚拟滚动
LazyForEach(dataSource, (item: ItemData) => {
  ListItem() {
    Text(item.text)
  }
}, (item: ItemData) => item.id.toString())
```

## TypeNode 的布局机制 / TypeNode Layout Mechanism

### 1. Flex 布局

```typescript
Flex({
  direction: FlexDirection.Row,
  justifyContent: FlexAlign.SpaceBetween,
  alignItems: ItemAlign.Center
}) {
  Text('Left')
  Text('Center')
  Text('Right')
}
```

### 2. 相对布局 RelativeContainer

```typescript
RelativeContainer() {
  Text('Top')
    .id('topText')
    .alignRules({
      top: { anchor: '__container__', align: VerticalAlign.Top },
      middle: { anchor: '__container__', align: HorizontalAlign.Center }
    })
  
  Text('Bottom')
    .id('bottomText')
    .alignRules({
      top: { anchor: 'topText', align: VerticalAlign.Bottom },
      middle: { anchor: '__container__', align: HorizontalAlign.Center }
    })
}
```

### 3. 网格布局 Grid

```typescript
Grid() {
  ForEach([1, 2, 3, 4, 5, 6], (item: number) => {
    GridItem() {
      Text(`Item ${item}`)
    }
  })
}
.columnsTemplate('1fr 1fr 1fr')
.rowsTemplate('1fr 1fr')
.columnsGap(10)
.rowsGap(10)
```

## TypeNode 事件处理 / TypeNode Event Handling

### 1. 点击事件

```typescript
Button('Click Me')
  .onClick((event: ClickEvent) => {
    console.log(`Clicked at x: ${event.x}, y: ${event.y}`)
  })
```

### 2. 触摸事件

```typescript
Column()
  .onTouch((event: TouchEvent) => {
    if (event.type === TouchType.Down) {
      console.log('Touch down')
    } else if (event.type === TouchType.Up) {
      console.log('Touch up')
    } else if (event.type === TouchType.Move) {
      console.log('Touch move')
    }
  })
```

### 3. 手势识别

```typescript
Text('Swipe Me')
  .gesture(
    SwipeGesture({ direction: SwipeDirection.Horizontal })
      .onAction((event: GestureEvent) => {
        console.log('Swiped')
      })
  )

Text('Pan Me')
  .gesture(
    PanGesture()
      .onActionStart((event: GestureEvent) => {
        console.log('Pan started')
      })
      .onActionUpdate((event: GestureEvent) => {
        console.log('Pan update')
      })
      .onActionEnd(() => {
        console.log('Pan ended')
      })
  )
```

## TypeNode 动画 / TypeNode Animation

### 1. 属性动画

```typescript
@State scale: number = 1

Text('Animate Me')
  .scale({ x: this.scale, y: this.scale })
  .onClick(() => {
    animateTo({
      duration: 300,
      curve: Curve.EaseInOut
    }, () => {
      this.scale = this.scale === 1 ? 1.5 : 1
    })
  })
```

### 2. 转场动画

```typescript
@State isVisible: boolean = true

if (this.isVisible) {
  Text('Fade In/Out')
    .transition({
      type: TransitionType.Insert,
      opacity: 0,
      translate: { x: 0, y: 100 }
    })
}

Button('Toggle')
  .onClick(() => {
    animateTo({ duration: 500 }, () => {
      this.isVisible = !this.isVisible
    })
  })
```

### 3. 显式动画

```typescript
@State rotateAngle: number = 0

Text('Rotate')
  .rotate({ angle: this.rotateAngle })
  .onClick(() => {
    animateTo({
      duration: 1000,
      curve: Curve.Linear,
      iterations: -1  // 无限循环
    }, () => {
      this.rotateAngle = 360
    })
  })
```

## TypeNode 最佳实践 / Best Practices

### 1. 组件拆分

将复杂的 UI 拆分为小的、可复用的组件：

```typescript
// 不推荐 - 单一大组件
@Component
struct LargeComponent {
  build() {
    Column() {
      // 大量嵌套的 UI 代码
    }
  }
}

// 推荐 - 拆分为多个小组件
@Component
struct Header {
  build() {
    Row() {
      // Header 内容
    }
  }
}

@Component
struct Content {
  build() {
    Column() {
      // Content 内容
    }
  }
}

@Component
struct MainPage {
  build() {
    Column() {
      Header()
      Content()
    }
  }
}
```

### 2. 状态最小化

只将必要的数据定义为状态：

```typescript
// 不推荐
@State firstName: string = ''
@State lastName: string = ''
@State fullName: string = ''  // 冗余状态

// 推荐
@State firstName: string = ''
@State lastName: string = ''

get fullName(): string {
  return `${this.firstName} ${this.lastName}`
}
```

### 3. 避免在 build 方法中进行复杂计算

```typescript
// 不推荐
build() {
  Text(this.complexCalculation())  // 每次重建都会计算
}

// 推荐
private cachedValue: string = ''

aboutToAppear() {
  this.cachedValue = this.complexCalculation()
}

build() {
  Text(this.cachedValue)
}
```

## 与 Jetpack Compose 的迁移指南 / Migration Guide from Jetpack Compose

### 基础组件对应关系 / Basic Component Mappings

| Jetpack Compose | HarmonyOS ArkUI | 说明 |
|-----------------|-----------------|------|
| `Text()` | `Text()` | 文本组件 |
| `Image()` | `Image()` | 图片组件 |
| `Button()` | `Button()` | 按钮组件 |
| `Column()` | `Column()` | 纵向布局 |
| `Row()` | `Row()` | 横向布局 |
| `Box()` | `Stack()` | 堆叠布局 |
| `LazyColumn()` | `List()` | 列表组件 |
| `Spacer()` | `Blank()` | 空白填充 |

### 状态管理对应关系 / State Management Mappings

| Jetpack Compose | HarmonyOS ArkUI | 说明 |
|-----------------|-----------------|------|
| `remember { }` | `@State` | 组件状态 |
| `mutableStateOf()` | `@State` | 可变状态 |
| `derivedStateOf()` | computed property | 派生状态 |
| `rememberSaveable()` | `@StorageLink` | 持久化状态 |
| `CompositionLocal` | `@Provide/@Consume` | 上下文传递 |

### 修饰符对应关系 / Modifier Mappings

| Jetpack Compose | HarmonyOS ArkUI | 说明 |
|-----------------|-----------------|------|
| `.padding()` | `.padding()` | 内边距 |
| `.background()` | `.backgroundColor()` | 背景 |
| `.clickable()` | `.onClick()` | 点击事件 |
| `.fillMaxWidth()` | `.width('100%')` | 填充宽度 |
| `.align()` | `.alignSelf()` | 对齐方式 |

## 参考资源 / References

### 官方文档 / Official Documentation
- [HarmonyOS 开发者文档](https://developer.harmonyos.com/)
- [ArkUI 开发指南](https://developer.harmonyos.com/cn/docs/documentation/doc-guides-V3/arkui-overview-0000001281480786-V3)
- [ArkTS 语言规范](https://developer.harmonyos.com/cn/docs/documentation/doc-guides-V3/arkts-get-started-0000001504769321-V3)

### 社区资源 / Community Resources
- [HarmonyOS 开发者社区](https://developer.huawei.com/consumer/cn/forum/home)
- [OpenHarmony 开源社区](https://gitee.com/openharmony)

## 总结 / Summary

TypeNode 是鸿蒙 ArkUI 框架的核心概念，它提供了一种声明式的方式来构建用户界面。对于熟悉 Jetpack Compose 的开发者来说，TypeNode 的概念和使用方式有很多相似之处，但也有其独特的特性和优化方式。

TypeNode is a core concept in the HarmonyOS ArkUI framework, providing a declarative way to build user interfaces. For developers familiar with Jetpack Compose, TypeNode concepts and usage patterns have many similarities, but also unique features and optimization approaches.

关键要点 / Key Takeaways:
- TypeNode 代表 UI 组件树中的节点类型
- 支持声明式 UI 和响应式状态管理
- 提供丰富的组件库和布局系统
- 拥有完善的生命周期管理
- 性能优化机制如 LazyForEach 和条件渲染
- 与 Jetpack Compose 有相似的设计理念但实现细节不同
