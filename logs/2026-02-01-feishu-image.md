# 飞书图片接收功能实现记录

**日期**: 2026-02-01  
**问题**: Clawdbot 通过飞书收到图片消息时，无法查看图片内容

## 问题分析

1. 飞书发送图片消息时，只传递 `image_key`，不会直接传图片数据
2. clawdbot-feishu 插件原本只实现了**上传**图片功能，没有实现**下载**
3. 需要调用飞书 API 用 `image_key` 下载图片，再传给 agent

## 需要的权限

在[飞书开放平台](https://open.feishu.cn)给应用开通：

| 权限 | 说明 |
|------|------|
| `im:resource` | 获取与上传图片或文件资源 |

这是**免审权限**，直接开通即可。

## 代码改动

### 1. `src/media.ts` - 添加下载函数

```typescript
export type DownloadImageResult = {
  buffer: Buffer;
  mimeType: string;
};

export type DownloadFileResult = {
  buffer: Buffer;
  fileName?: string;
  mimeType?: string;
};

/**
 * Download an image from Feishu using image_key
 */
export async function downloadImageFeishu(params: {
  cfg: ClawdbotConfig;
  imageKey: string;
}): Promise<DownloadImageResult> {
  const { cfg, imageKey } = params;
  const feishuCfg = cfg.channels?.feishu as FeishuConfig | undefined;
  if (!feishuCfg) {
    throw new Error("Feishu channel not configured");
  }

  const client = createFeishuClient(feishuCfg);

  const response = await client.im.image.get({
    path: { image_key: imageKey },
  });

  const responseAny = response as any;
  
  // SDK 返回带有 getReadableStream() 方法的对象
  if (typeof responseAny.getReadableStream === 'function') {
    const stream = await responseAny.getReadableStream();
    const chunks: Buffer[] = [];
    for await (const chunk of stream) {
      chunks.push(Buffer.isBuffer(chunk) ? chunk : Buffer.from(chunk));
    }
    const buffer = Buffer.concat(chunks);
    const mimeType = responseAny.headers?.['content-type'] || 'image/png';
    return { buffer, mimeType };
  }

  throw new Error("Feishu image download failed: unexpected response format");
}

/**
 * Download a file from a message using messageId and fileKey
 */
export async function downloadMessageFileFeishu(params: {
  cfg: ClawdbotConfig;
  messageId: string;
  fileKey: string;
  type: "image" | "file";
}): Promise<DownloadFileResult> {
  // 类似实现，使用 client.im.messageResource.get()
}
```

### 2. `src/bot.ts` - 处理图片消息

```typescript
// 导入下载函数
import { downloadMessageFileFeishu } from "./media.js";

// 修改消息内容解析
type ParsedMessageContent = {
  text: string;
  imageKey?: string;
  fileKey?: string;
};

function parseMessageContent(content: string, messageType: string): ParsedMessageContent {
  try {
    const parsed = JSON.parse(content);
    if (messageType === "text") {
      return { text: parsed.text || "" };
    }
    if (messageType === "image") {
      return { 
        text: `{"image_key":"${parsed.image_key}"}`,
        imageKey: parsed.image_key 
      };
    }
    // ... 其他类型
  } catch {
    return { text: content };
  }
}

// 在消息处理中下载图片
if (ctx.imageKey) {
  try {
    const result = await downloadMessageFileFeishu({
      cfg,
      messageId: ctx.messageId,
      fileKey: ctx.imageKey,
      type: "image",
    });
    // 将图片作为 attachment 传给 agent
    imageAttachment = { buffer: result.buffer, mimeType };
  } catch (err) {
    log(`feishu: failed to download image: ${String(err)}`);
  }
}

// 构建 attachments
const attachments = imageAttachment
  ? [{
      type: "image" as const,
      mimeType: imageAttachment.mimeType,
      data: imageAttachment.buffer.toString("base64"),
    }]
  : undefined;

// 传给 agent
const ctxPayload = core.channel.reply.finalizeInboundContext({
  // ... 其他参数
  Attachments: attachments,
});
```

### 3. `index.ts` - 导出新函数

```typescript
export {
  uploadImageFeishu,
  uploadFileFeishu,
  sendImageFeishu,
  sendFileFeishu,
  sendMediaFeishu,
  downloadImageFeishu,        // 新增
  downloadMessageFileFeishu,  // 新增
} from "./src/media.js";
```

## 关键发现

飞书 SDK 的文件下载 API 返回的不是直接的 Buffer，而是一个带有以下方法的对象：

```typescript
{
  writeFile: (path: string) => Promise<void>,  // 直接写入文件
  getReadableStream: () => Promise<Readable>,  // 获取可读流
  headers: { 'content-type': string, ... }     // 响应头
}
```

需要用 `getReadableStream()` 获取流，然后读取成 Buffer。

## 测试结果

成功下载并查看了一张 110987 bytes 的 JPEG 图片（Memory-as-a-Tool 架构图）。

## 待优化

- [ ] 处理富文本消息（post 类型）中的图片
- [ ] 支持文件下载
- [ ] 图片大小限制检查

---

*By ClawdBenzema 🦞*