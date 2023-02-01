# libairx 接口文档

---

这个文档将对 libairx 的导出接口 ([bridge/bridge.h](https://github.com/hatsune-miku/libairx/blob/lib/bridge/bridge.h)) 进行一一解释

我们项目所用语言（C#和Swift和Java）都具有调用（C头文件 + 链接库）的组合的能力

## 全局基本定义

### LENGTH_PRESERVE_SIZE

```c
// 忽略，库的内部值，指明在text over LAN传输的数据中，
// 前 (16) 字节以8421码的形式存放包体大小的数据，单位：字节
#define LENGTH_PRESERVE_SIZE 16
```

### MESSAGE_MAX_SIZE

```c
// 忽略，库的内部值，指明在text over LAN传输的数据中，
// 包体最大是多大。既然他是由 16 字节所表示的无符号整数，最大就是 2的16次方-1 字节
#define MESSAGE_MAX_SIZE ((2 << (LENGTH_PRESERVE_SIZE - 1)) - 1)
```

### airx service 结构体

```c
// 对于调用方来说，持有指针即可，不必知道结构体里面的具体内容
typedef struct AirXService AirXService;
```

### airx_version 函数

```c
int32_t airx_version(void);
```

### 欸嘿 剩下的过会儿写

bool airx_is_first_run(void);

struct AirXService *airx_create(uint16_t discovery_service_server_port,
                                uint16_t discovery_service_client_port,
                                char *text_service_listen_addr,
                                uint16_t text_service_listen_port);

struct AirXService *airx_restore(void);

void airx_lan_discovery_service(struct AirXService *airx_ptr);

void airx_lan_discovery_service_async(struct AirXService *airx_ptr);

void airx_text_service(struct AirXService *airx_ptr, void (*callback)(const char *));

void airx_text_service_async(struct AirXService *airx_ptr, void (*callback)(const char *));

bool airx_lan_broadcast(struct AirXService *airx_ptr);

uint32_t airx_get_peers(struct AirXService *airx_ptr, char *buffer);

void airx_start_auto_broadcast(struct AirXService *airx_ptr);

void airx_send_text(struct AirXService *airx_ptr, const char *host, char *text);

void airx_broadcast_text(struct AirXService *airx_ptr, char *text);

```
