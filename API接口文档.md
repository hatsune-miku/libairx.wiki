# libairx API Documentation

English Version: [API Documentation]() (Not ready yet)

---

这个文档将对 libairx 的导出接口 ([bridge/bridge.h](https://github.com/hatsune-miku/libairx/blob/lib/bridge/bridge.h)) 进行一一解释

## 全局基本定义

### LENGTH_PRESERVE_SIZE

忽略，库的内部值，指明在 text over LAN 传输的数据中，前 (16) 字节以 8421 码的形式存放包体大小的数据，单位：字节

```c
#define LENGTH_PRESERVE_SIZE 16
```

---

### MESSAGE_MAX_SIZE

忽略，库的内部值，指明在 text over LAN 传输的数据中，包体最大是多大。既然他是由 16 字节所表示的无符号整数，最大就是 2 的 16 次方-1 字节

```c
#define MESSAGE_MAX_SIZE ((2 << (LENGTH_PRESERVE_SIZE - 1)) - 1)
```

---

### airx service 结构体

对于调用方来说，持有指针即可，不必知道结构体里面的具体内容

```c
typedef struct AirXService AirXService;
```

---

## API 定义

### airx_version 函数

返回一个形似 2023XXXX 的整数，代表 libairx 的版本号。这个函数主要用于判断你的程序是否成功地和库对接上了。

```c
int32_t airx_version(void);
```

比如在 swift 中判断对接是否成功：

```swift
if aix_version() > 20230000 {
  // 对接成功！
} else {
  // 如果失败，多半不会走到else分支
  // 而是整个程序会崩溃退出～
}
```

---

### airx_is_first_run 函数

在每次你的程序冷启动时，仅第一次调用此函数会得到 true，后续都会得到 false。只有你的程序完全关闭（连进程都结束了），再重新打开时，它才会再一次返回 true

大部分情况这是个没卵用的函数，实际上我也是为了配合 electron 那个前端才做的这个函数，它情况特殊，页面刷新之后程序就以为自己重启了，从而导致重复启动 airx service

```c
bool airx_is_first_run(void);
```

---

### airx_create 函数

_从这里开始划重点。_ 这个函数创建 `AirxService` 对象并保证它不被 gc，然后返回他的指针。

调用方应当保存好返回值，建议使用 `OpaquePointer` 类型 (Swift) 或者 `IntPtr` 类型 (C#)

```c
struct AirXService *airx_create(
    uint16_t discovery_service_server_port,  /* 发现服务的服务端端口，可取9818 */
    uint16_t discovery_service_client_port,  /* 发现服务的客户端端口，推荐取0 */
    char *text_service_listen_addr,          /* LAN文本服务的绑定地址，推荐"0.0.0.0" */
    uint16_t text_service_listen_port        /* 文本服务的服务端端口，可取9819，不要和发现服务冲突 */,
    uint8_t group_identity                   /* 组标识，用于区分不同的组，范围0~255 */
)
```

其中 `group_identity` 代表组标识，在同一子网中，只有组标识相同的设备才能互相发现、从而互相同步剪贴板。最热闹的组大概是 `0`。注：libairx 并没有使用组播来实现网络发现，而是使用的 UDP 广播。这个组标识完全是程序自己的逻辑，和组播没有关系。

注意这一步仅仅是创建了对象，而并没有启动服务。

---

### airx_restore 函数

以防调用方忘了保存 `airx_create` 的返回值，这个函数可以返回上一次创建的 `AirXService` 对象的指针。

其实是我在 electron 的演示项目里，不知道怎么保存全局状态，所以才做了这个函数，让库帮我保存。

```c
struct AirXService *airx_restore(void);
```

---

### airx_lan_discovery_service 函数

在当前线程启动发现服务，这个服务会在局域网内广播自己的存在，以便其他 airx 可以发现自己。

建议在通过 `airx_create` 得到指针后，随即就调用此函数。

调用方应当在新线程中调用此函数，以免阻塞主线程。

注意第二个参数，这是一个回调函数，返回一个布尔类型，用于判断是否应该中断服务。哪怕调用方不需要这个功能，也**不可以**传入 `NULL`，而是应当传入一个总是返回 `true` 的函数。

```c
void airx_lan_discovery_service(struct AirXService *airx_ptr, bool (*should_interrupt)(void));
```

libairx 会在每当新设备发现出现 timeout 的空当时调用 `should_interrupt`，基本上一秒一次。当 `should_interrupt` 返回 `true` 时，服务会中断，然后`airx_lan_discovery_service` 函数会立刻返回。

如果服务过程中遇到 `recv` 操作出错，会立刻返回。

---

### airx_lan_discovery_service_async 函数

和上面的区别在于，这个函数自动在新线程中调用 `airx_lan_discovery_service`，使得调用方不需要自己再开新线程。

```c
void airx_lan_discovery_service_async(struct AirXService *airx_ptr, bool (*should_interrupt)(void));
```

所开的线程和 `airx_lan_discovery_service` 有一样的结束条件。

---

### airx_text_service 函数

在当前线程启动文本服务，这个服务会在局域网内监听其他 airx 的文本消息。

```c
void airx_text_service(
    struct AirXService *airx_ptr,
    void (*callback)(const char*),
    bool (*should_interrupt)(void)
);
```

建议在通过 `airx_create` 得到指针后，随即也调用此函数。

调用方应当在另一个新线程中调用此函数，以免阻塞主线程和上述发现服务。

注意此函数的第二个参数，这是一个回调函数，当有其他 airx 发送文本消息时，会调用此函数。这个回调函数应当由调用方来实现。哪怕调用方不需要这个功能，也**不可以**传入 `NULL`，而是应当传入一个空函数。

注意此函数的第三个参数，这也是一个回调函数，返回一个布尔类型，用于判断是否应该中断服务。哪怕调用方不需要这个功能，也**不可以**传入 `NULL`，而是应当传入一个总是返回 `true` 的函数。

libairx 会在每当 `recv` 操作出现 timeout 的空当时调用 `should_interrupt`，基本上一秒一次。当 `should_interrupt` 返回 `true` 时，服务会中断，然后`airx_text_service` 函数会立刻返回。

如果服务过程中遇到 `recv` 操作出错，会立刻返回。

---

### airx_text_service_async 函数

和上面的区别在于，这个函数自动在新线程中调用 `airx_text_service`，使得调用方不需要自己再开新线程。

```c
void airx_text_service_async(
    struct AirXService *airx_ptr,
    void (*callback)(const char*),
    bool (*should_interrupt)(void)
);
```

所开的线程和 `airx_text_service` 有一样的结束条件。

---

### airx_lan_broadcast 函数

立刻在 LAN 上广播自己的存在，使得其他 airx 可以发现自己。

不再推荐使用，现在调用方完全无需主动调用此函数，发现服务不再依赖频繁广播。

```c
bool airx_lan_broadcast(struct AirXService *airx_ptr);
```

---

### airx_start_auto_broadcast 函数

**非常不推荐使用。**

```c
void airx_start_auto_broadcast(struct AirXService *airx_ptr);
```

这个函数自动在新线程中周期性地调用 `airx_lan_broadcast`，使得调用方不需要自己再开新线程。

不仅现在不再需要主动调用 `airx_lan_broadcast`，而且这个函数没有对应的结束条件，会与进程同寿，一直运行下去。重复调用还会导致多个线程同时运行，造成非常频繁的网络广播，严重浪费资源。

---

### airx_get_peers 函数

```c
uint32_t airx_get_peers(struct AirXService *airx_ptr, char *buffer);
```

获取当前已经发现的所有 LAN 上的 airx 的 IP 地址，以以下字符串形式，写入 buffer：

```text
192.168.1.1,192.168.1.2,192.168.1.3
```

也就是

```text
IP1,IP2,IP3
```

返回值是写入的字节数，不包括结尾的 `\0`。其中，buffer 建议定义为

Swift

```swift
let buffer = UnsafePointer<CChar>.allocate(capacity: 2048)
```

C#

```csharp
char[] buffer = new char[2048];
```

---

### airx_send_text 函数

发送文本消息给指定的 IP 地址。如果对方也运行着 airx，那么对方的 `airx_text_service` 的回调函数会被调用。

```c
void airx_send_text(struct AirXService *airx_ptr, const char *host, char *text);
```

---

### airx_broadcast_text 函数

依次给所有已经发现的 IP 地址（总是和 `airx_get_peers` 的名单一样）发送文本消息。如果对方也运行着 airx，那么对方的 `airx_text_service` 的回调函数会被调用。

一般推荐使用这个而非上面那个，因为上面那个需要手动指定 IP 地址，而这个不需要，直接群发。

```c
void airx_broadcast_text(struct AirXService *airx_ptr, char *text);
```
