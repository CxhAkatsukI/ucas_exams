# Advanced Principles of Operating System 期末考试 (2024)

> 本试卷根据网上公开的考后回忆整理，只给题目；题目表述和顺序可能与原卷略有出入。
> 来源是一份标注了分值的思考题清单，本卷的 6 道题根据其中的分值标注认定。
> 题中代码均为 Linux 0.11 内核源码，根据回忆的函数名从源码中补全，与原卷所印的代码（范围、注释）可能不同。

### 一、`jmpi 0,8` 的含义（10 分）

setup 程序的最后一条指令是 `jmpi 0,8`。为什么这个 8 不能简单地当作数字 8 看待？它究竟有什么内涵？

---

### 二、copy_process 的参数（10 分）

copy_process 函数的最后五个参数是 `long eip,long cs,long eflags,long esp,long ss`。查看栈结构，确实存在这五个参数；其他参数的压栈代码都能找到，却找不到这五个参数的压栈代码，在反汇编代码中也查不到。解释其原因，并详细论证其他所有参数是如何传入的。

---

### 三、copy_page_tables 代码分析（20 分）

copy_page_tables 函数的代码如下。分析该代码，叙述父进程如何为子进程复制页表。

```c
int copy_page_tables(unsigned long from,unsigned long to,long size)
{
	unsigned long * from_page_table;
	unsigned long * to_page_table;
	unsigned long this_page;
	unsigned long * from_dir, * to_dir;
	unsigned long nr;

	if ((from&0x3fffff) || (to&0x3fffff))
		panic("copy_page_tables called with wrong alignment");
	from_dir = (unsigned long *) ((from>>20) & 0xffc); /* _pg_dir = 0 */
	to_dir = (unsigned long *) ((to>>20) & 0xffc);
	size = ((unsigned) (size+0x3fffff)) >> 22;
	for( ; size-->0 ; from_dir++,to_dir++) {
		if (1 & *to_dir)
			panic("copy_page_tables: already exist");
		if (!(1 & *from_dir))
			continue;
		from_page_table = (unsigned long *) (0xfffff000 & *from_dir);
		if (!(to_page_table = (unsigned long *) get_free_page()))
			return -1;	/* Out of memory, see freeing */
		*to_dir = ((unsigned long) to_page_table) | 7;
		nr = (from==0)?0xA0:1024;
		for ( ; nr-- > 0 ; from_page_table++,to_page_table++) {
			this_page = *from_page_table;
			if (!(1 & this_page))
				continue;
			this_page &= ~2;
			*to_page_table = this_page;
			if (this_page > LOW_MEM) {
				*from_page_table = this_page;
				this_page -= LOW_MEM;
				this_page >>= 12;
				mem_map[this_page]++;
			}
		}
	}
	invalidate();
	return 0;
}
```

---

### 四、fork 的两次执行（20 分）

进程 0 调用 fork() 创建进程 1。跟踪代码时发现，fork 的代码执行了两次：第一次执行 fork 之后，跳过 init()，直接执行了 `for(;;) pause()`；第二次执行 fork 之后，执行了 init()。但是，代码中既没有转向 fork 的 goto 语句，也没有循环语句。

是什么原因导致 fork 的代码被反复执行？说明理由（可以图示），并给出代码证据。

---

### 五、读数据到缓冲块（20 分）

分析将数据读入缓冲块的代码，并画出流程图。

> 原卷给出了代码，但回忆中没有说明具体是哪一段，此处未附。

---

### 六、do_no_page 代码分析（20 分）

do_no_page 函数的代码如下，分析这段代码起什么作用。

```c
void do_no_page(unsigned long error_code,unsigned long address)
{
	int nr[4];
	unsigned long tmp;
	unsigned long page;
	int block,i;

	address &= 0xfffff000;
	tmp = address - current->start_code;
	if (!current->executable || tmp >= current->end_data) {
		get_empty_page(address);
		return;
	}
	if (share_page(tmp))
		return;
	if (!(page = get_free_page()))
		oom();
/* remember that 1 block is used for header */
	block = 1 + tmp/BLOCK_SIZE;
	for (i=0 ; i<4 ; block++,i++)
		nr[i] = bmap(current->executable,block);
	bread_page(page,current->executable->i_dev,nr);
	i = tmp + 4096 - current->end_data;
	tmp = page + 4096;
	while (i-- > 0) {
		tmp--;
		*(char *)tmp = 0;
	}
	if (put_page(page,address))
		return;
	free_page(page);
	oom();
}
```
