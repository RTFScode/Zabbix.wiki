## 从`main`函数入手
> 分析`zabbix_server`首先找到main函数， 根据`main`函数的流程分析`zabbix_server`的框架。

- `main`
  -  `main`函数的最后`daemon_start()`函数中是`zabbix_server`功能的实现，`main`函数前面的逻辑是解析命令行参数，加载配置文件，目前不做分析。
- `daemon_start()`
  - 进入`daemon_start()`函数，函数中前面的逻辑是设置用户权限以及信号注册，返回`MAIN_ZABBIX_ENTRY()`。
- `MAIN_ZABBIX_ENTRY()`
  -  `MAIN_ZABBIX_ENTRY()`函数中进行了模块的加载`zbx_load_modules()`以及初始化各个`cache`、初始化一些必要的组件、连接数据库、创建各个子进程来执行相应的功能。
  

### 简单分析子进程创建过程

> 不同进程执行各自的功能，各自的功能通过类型进行区分，这些类型是通过宏定义的，(个人觉得这个可以采用枚举类型)

- `zbx_thread_start()`子进程创建以及初始化函数
  - 参数函数名称，进程变量，for example`zbx_thread_start(dbconfig_thread, &thread_args)`,第一个参数类型是`#define ZBX_THREAD_ENTRY_POINTER(pointer_name) \
		unsigned (__stdcall *pointer_name)(void *)`,是一个函数指针。
  - 函数实现：
```
....
/*
通过for来创建子进程，zbx_child_fork的实现是：
....
	fflush(stdout);
	fflush(stderr);
	return fork();
*/
if (0 == (thread = zbx_child_fork()))	/* child process */
	{
		(*handler)(thread_args); //执行子进程相应的函数

		/* The zbx_thread_exit must be called from the handler. */
		/* And in normal case the program will never reach this point. */
		zbx_thread_exit(EXIT_SUCCESS);
		/* program will never reach this point */
	}
	else if (-1 == thread)
	{
		zbx_error("failed to fork: %s", zbx_strerror(errno));
		thread = (ZBX_THREAD_HANDLE)ZBX_THREAD_ERROR;
	}
#endif
	return thread;  //1 主进程  0 子进程
```
