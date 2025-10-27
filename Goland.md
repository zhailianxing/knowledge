# 1.面向对象三大特性

封装、继承、多态

## 1.1 封装

 “封装” 指的是可以**隐藏对象的内部属性和实现细节**，仅对外**提供公开接口调用**，这样子用户就不需要关注你内部是怎么实现的。
Go 中的属性访问权限，通过首字母大小写来控制。

- 首字母大写，代表是公共的、可被外部访问的。
- 首字母小写，代表是私有的，不可以被外部访问。

下面声明了一个结构体 Animal，其属性 name 为小写。提供 Setter 和 Getter 的方法，用于统一的访问和设置控制。

```
type Animal struct {
    name string
}

func NewAnimal() *Animal {
     return &Animal{}
}

func (p *Animal) SetName(name string) {
     p.name = name
}

func (p *Animal) GetName() string {
     return p.name
}
```

## 1.2 继承

“继承” 指的是子类继承父类的特征和行为，使得子类对象（实例）具有父类的属性和方法。

实现方式： **组合**或**匿名组合**

```
type Animal struct {
     Name string
}

type Cat struct {
     Animal  // 匿名组合
     FeatureA string
}

type Dog struct {
     Animal
     FeatureB string
}
```

我们声明了 Cat 和 Dog 结构体，其在内部**匿名组合**了 Animal 结构体。因此 Cat 和 Dog 的实例都可以调用 Animal 结构体的方法：

```
func main() {
     p := NewAnimal()
     p.SetName("我是搬运工，去给煎鱼点赞~")

     dog := Dog{Animal: *p}
     fmt.Println(dog.GetName())
}
```



## 1.3 多态

 “多态” 指的同一个行为具有多种不同表现形式或形态的能力。 父类定义了方法，在不同的子类中有不同的表现形式

实现方式：  **匿名**接口

```
type AnimalSounder interface {
     MakeSound()
}

func MakeSomeSound(animalSounder AnimalSounder) {		// 参数是AnimalSounder接口类型
     animalSounder.MakeSound()
}
```

我们声明了2块内容：

+ 接口类型 AnimalSounder, 内部定义MakeSound方法
+ MakeSomeSound 方法，其接受 AnimalSounder 接口类型作为入参。

在 Go 中，只要子类的 Cat 和 Dog 的实例也实现了 MakeSound方法，那么我们就可以认为他是 AnimalSounder 接口类型：

```
type AnimalSounder interface {
     MakeSound()
}

func MakeSomeSound(animalSounder AnimalSounder) {
     animalSounder.MakeSound()
}

func (c *Cat) MakeSound() {
     fmt.Println("煎鱼是煎鱼")
}

func (c *Dog) MakeSound() {
     fmt.Println("煎鱼其实不是煎鱼")
}

func main() {
     MakeSomeSound(&Cat{})
     MakeSomeSound(&Dog{})
}
```



# 2.make 和 new的区别

- **`new`**：通用内存分配，返回指针，仅初始化零值，适用于所有类型。
- **`make`**：专用初始化工具，返回类型本身，仅用于引用类型，针对 `slice`、`map`、`channel` 进行必要的结构初始化，使其可直接使用。

## **1. 作用对象不同**

- **`new(T)`**：用于给任意类型 `T` 分配内存，返回的是指向该类型零值的指针（即 `*T` 类型）。支持所有类型（包括基本类型、结构体、指针等）。
- **`make(T, args)`**：仅用于给 **引用类型** 分配内存并初始化，返回的是该类型本身（非指针）。仅支持 3 种引用类型：`slice`、`map`、`channel`。

## **2. 内存初始化方式不同**

- **`new(T)`**：仅分配内存，然后将内存初始化为类型 `T` 的 **零值**，不进行额外初始化。

  例如：`new(int)` 返回 `*int`，指向 0；`new([]int)` 返回 `*[]int`，指向 `nil` 切片。

- **`make(T, args)`**：不仅分配内存，还会对引用类型进行 **特定初始化**（如设置长度、容量、初始化内部结构等），使其处于可用状态。

  例如：`make([]int, 2, 5)` 返回一个长度为 2、容量为 5 的可用切片；`make(map[string]int)` 返回一个初始化后的空 map（非 `nil`）。

## **3. 返回值类型不同**

- **`new(T)`**：返回 `*T`（指向 `T` 类型的指针）。
- **`make(T, args)`**：返回 `T`（引用类型本身）。

```
// new 的使用
var p *int
p = new(int)    // p 是 *int 类型，指向 0（int 的零值）
fmt.Println(*p) // 输出：0

var s *[]int
s = new([]int)  // s 是 *[]int 类型，指向 nil 切片（未初始化）
fmt.Println(*s) // 输出：[]（但实际是 nil 切片，无法直接使用）

// make 的使用
slice := make([]int, 2)   // 返回 []int 类型，长度 2，值为 [0, 0]
m := make(map[string]int) // 返回 map[string]int 类型，已初始化（非 nil）
ch := make(chan int, 10)  // 返回 chan int 类型，带缓冲的通道
```

















2.mysql



3.redis



4.消息队列



