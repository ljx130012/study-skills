# 一次导出失败之后，下一次还能正常工作吗？

[Study Wiki](../skills/study-wiki/SKILL.md) · [Problem Coach](../skills/problem-coach/SKILL.md) · C++17 自学练习

> $study-wiki $problem-coach 我能背出 RAII，但写到中途失败的分支就不确定了。用一个能运行的小任务帮我练。

## 先做一个判断

编辑器在整个会话期间保留调色板。每次导出只在工作期间占用一个渲染名额，失败也要归还。导出函数抛出异常，调用者捕获后马上重试。重试前，哪些东西应该仍然可用？哪些应该已释放？

如果你认为调色板也应销毁，先追踪谁还要用它。若你知道名额要归还，却打算给每条退出路径各写一遍清理代码，先列出所有出口，包括调用者看不见的异常。

## 独立实现

把下面的代码保存为 `export.cpp`。只修改 `render`，让测试通过。`Palette` 由外部管理，`paint` 调用时必须有且仅有一个已占用名额。失败必须传回调用者。练习中计数器模拟单线程名额池。

```cpp
#include <cassert>
#include <stdexcept>

struct Palette { int ink = 7; };
int busy = 0;

struct Slot {
    Slot() { ++busy; }
    Slot(const Slot&) = delete;
    Slot& operator=(const Slot&) = delete;
    ~Slot() { --busy; }
};

int paint(const Palette& p, bool fail) {
    assert(busy == 1);
    if (fail) throw std::runtime_error("export failed");
    return p.ink;
}

int render(const Palette& p, bool fail) {
    // Replace this line.
    return paint(p, fail);
}

int main() {
    Palette p;
    try {
        render(p, true);
        assert(false);
    } catch (const std::runtime_error&) {
        assert(busy == 0);
    }
    p.ink = 12;
    int result = render(p, false);
    assert(result == 12 && busy == 0);
}
```

用 `g++ -std=c++17 -Wall -Wextra export.cpp -o export_test` 编译，保持断言开启。运行程序时，原始框架应在首次调用 `paint` 时触发断言。正确实现应正常退出且无输出。

<details>
<summary>提示一</summary>

画出两次调用的起止时间。把调色板和名额各画成一段线，哪一段只需要覆盖一次调用？

</details>

<details>
<summary>提示二</summary>

正常返回和抛异常都会离开哪个作用域？让那个作用域中已经构造好的对象负责归还名额。

</details>

<details>
<summary>核对实现和理由</summary>

```cpp
int render(const Palette& p, bool fail) {
    Slot slot;
    return paint(p, fail);
}
```

`Slot` 在进入 `paint` 前构造。正常返回或异常向外传播时，局部对象的析构函数都会归还名额。调色板通过引用借用，调用者仍拥有它。若改用静态局部 `Slot`，第一次失败后名额会继续占用，重试前的断言就能发现问题。

</details>

## 换条件再判一次

现在 `render` 只负责把工作放入队列，函数返回时绘制还没开始。名额需要从提交时占到绘制结束，提交后编辑器可以关闭。原实现还能保证什么？谁保存颜色，谁负责归还名额？

<details>
<summary>验收依据</summary>

函数返回时局部名额已经释放，原引用也可能在后台使用前失效。一个方案是让队列持有工作对象，工作对象保存调色板副本，并在自身构造时取得名额。工作结束或取消时销毁它。队列可转移指向工作对象的独占指针，无需复制 `Slot`。验收时分别检查提交失败、排队期间、正常完成和取消。能说明对象活到哪一步，比只写一个智能指针名称更有说服力。

</details>

## 如果异常在构造期间发生

在原练习中加一个对象，首个成员是 `Slot slot;`，构造函数体第一句就抛异常。预测该对象本身的析构函数和成员析构函数各会不会执行。写出可以区分两种情况的断言。

<details>
<summary>提示</summary>

分别记录完整构造结束的对象和还在构造中的对象。

</details>

<details>
<summary>可独立插入原程序的测试</summary>

把下段加入原来的 `main` 开头。外层对象的构造没有完成，因此不会调用其析构函数。已经完成构造的成员仍会按逆序销毁。若改成在构造函数体内用裸指针申请名额，仅在外层析构中释放，异常路径就会漏掉清理。

```cpp
bool destroyed = false;
struct Job {
    Slot slot;
    bool& flag;
    explicit Job(bool& f) : flag(f) { throw std::runtime_error("setup"); }
    ~Job() { flag = true; }
};
try { Job job(destroyed); assert(false); }
catch (const std::runtime_error&) { assert(!destroyed && busy == 0); }
```

</details>
