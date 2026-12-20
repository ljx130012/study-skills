# 一次导出失败之后，下一次还能正常工作吗？

[Study Wiki](../skills/study-wiki/SKILL.md) · [Problem Coach](../skills/problem-coach/SKILL.md) · C++17 自学练习

> $study-wiki $problem-coach 我能背出 RAII，但写到中途失败的分支就不确定了。用一个能运行的小任务帮我练。

## 先做一个判断

编辑器在整个会话期间保留调色板。每次导出都需要临时占用一个渲染名额，无论导出成功还是失败，都应在本次工作结束时归还名额。若导出函数抛出异常，调用者捕获异常后立即重试，此时调色板和渲染名额应分别处于什么状态？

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

调用 `paint` 之前，程序先构造局部对象 `Slot`，取得一个渲染名额。若 `paint` 正常返回，离开作用域时会调用局部对象的析构函数。若它抛出异常，则在异常传播到调用者的过程中，已经完成构造的局部对象也会被销毁。因此两种情况都能及时归还名额。调色板由调用者管理，`render` 只通过引用访问它，函数结束后仍可再次使用。若把 `Slot` 改为静态局部对象，它的生存期将延续到本次调用结束之后，重试前检查剩余名额的断言就会失败。

</details>

## 异步执行时的资源管理

现在 `render` 只负责把工作放入队列，函数返回时绘制还没开始。名额需要从提交时占到绘制结束，提交后编辑器可以关闭。原实现还能保证什么？谁保存颜色，谁负责归还名额？

<details>
<summary>参考解答及验证方法</summary>

原程序中的局部对象会在 `render` 返回时归还名额，此时后台任务可能还未开始。编辑器关闭后，原来引用的调色板也可能已经销毁。可以让队列保存一个任务对象，由该对象保存调色板的副本，并在构造时取得渲染名额。任务完成或取消时销毁任务对象，随之归还名额。队列可以通过移动独占指针取得任务对象的所有权，无需复制 `Slot`。验证时应分别检查提交失败、排队等待、正常完成和取消这四种情况下的名额数及调色板的生存期。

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
