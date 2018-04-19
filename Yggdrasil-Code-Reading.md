# Yggdrasil Code Reading

## verify.py

入口程序，通过shell调用

```
    ('test_waldisk.py', 'WAL Layer'),
    ('test_xv6inode.py ', 'Inode layer'),
    ('test_dirspec.py', 'Directory layer'),
    ('test_bitmap.py', 'Bitmap disk refinement'),
    ('test_inodepack.py', 'Inode disk refinement'),
    ('test_partition.py', 'Multi disk partition refinement')
```
六个测试程序。

## test_waldisk.py

这个程序是用来测试WAL Layer的。总体上，使用python的unittest框架来自动执行以test开头的两个程序。

`test_idempotent_recovery`函数：测试Def 3:r(f(x, b), true) = r(x, true)。这个函数首先创建了一个`Machine`对象，这个类是在`yggdrasil/diskspec.py`中定义的。这个函数主要分为四步

1. 对恢复后的情况的检验
2. 得到未crash恢复之后的磁盘状态x
3. 得到crash恢复之后的磁盘状态y
4. 检验x == y

`test_atomic`函数：证明Def 6，也即crash之后再恢复的状态为crash之前的状态或者已经执行过crash时的操作的状态。