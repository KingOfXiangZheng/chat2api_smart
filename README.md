# https://www.openproxy.cn/token-free/#/

## 已经逆向平台：
### 1. DeepSeek（`chat.deepseek.com`）
| 路由名 | `model_type` | `search_enabled` | `thinking_enabled` |
|--------|-------------|-----------------|-------------------|
| `deepseek-chat` | `default` | - | - |
| `deepseek-coder` | `default` | - | - |
| `deepseek-think` | `expert` | - | ✅ |
| `deepseek-r1` | `expert` | - | ✅ |
| `deepseek-search` | `default` | ✅ | - |
| `deepseek-r1-search` | `expert` | ✅ | ✅ |
| `deepseek-think-search` | `expert` | ✅ | ✅ |
| `deepseek-r1-silent` | `expert` | - | ✅ |
| `deepseek-search-silent` | `default` | ✅ | - |
| `deepseek-r1-fold` | `expert` | - | ✅ |
| `deepseek-think-fold` | `expert` | - | ✅ |

> DeepSeek 不传具体 model 名，通过 `model_type: "expert"/"default"` + flags 区分

---

### 2. Kimi/Moonshot（`kimi.moonshot.cn`）
| 路由名 | 实际 `kimiplus_id` |
|--------|-------------------|
| `kimi` | `"kimi"` |
| `kimi-search` | `"kimi"` + `use_search: true` |
| `kimi-vision` | `"kimi"` + image attachment |

> Kimi 所有变体都走 K2.6 主模型，通过参数开启搜索/视觉

---

### 3. Qwen/通义（`tongyi.aliyun.com`）
| 路由名 | 实际请求 |
|--------|---------|
| `qwen` | `"model": ""`（留空，服务端默认） |
| `qwen-vision` | `"model": ""` + image content |

> 通义网页端不传具体模型名

---

### 4. Qwen Chat（`chat.qwen.ai`）
| 路由名 | 实际 `server_model` | `thinking_mode` |
|--------|--------------------|----------------|
| `qwen-chat` | `qwen3.6-plus` | `auto` |
| `qwen-chat-fast` | `qwen3.6-plus` | `off` |
| `qwen-chat-think` | `qwen3.6-plus` | `on` |
| `qwen-chat-max` | `qwen3.6-max-preview` | `auto` |
| `qwen-chat-27b` | `qwen3.6-27b` | `auto` |

---

### 5. GLM/智谱（`chatglm.cn`）
| 路由名 | 实际 `assistant_id` | `chat_mode` |
|--------|-------------------|------------|
| `glm` | `65940acff94777010aa6b796` | `zero` |
| `glm-think` | `676411c38945bbc58a905d31` | `zero` |
| `glm-zero` | `676411c38945bbc58a905d31` | `zero` |
| `glm-vision` | `65940acff94777010aa6b796` + image | `zero` |

> GLM 通过 `assistant_id` 区分模型，think/zero 共用同一个 reasoning assistant

---

### 6. Doubao/豆包（`doubao.com`）
| 路由名 | 实际请求 |
|--------|---------|
| `doubao` | 无 model 字段，通过 Samantha 协议 event_type 区分 |

> 豆包网页端只有一个聊天模型，无细分变体

---

### 7. Step/跃问（`stepfun.com`）
| 路由名 | 实际请求 JSON |
|--------|-------------|
| `step` | `{"characterID": "1", "config": {"model": "step-auto", "enableReasoning": true, "enableSearch": true}}` |

---

### 8. Spark/讯飞星火（`xinghuo.xfyun.cn`）
| 路由名 | 实际请求 |
|--------|---------|
| `spark` | 纯文本，`text_from_messages` |
| `spark-vision` | 纯文本，含图片引用 URL（`multi_image_url`） |

> 星火网页端不传 model 名，仅通过文本内容区分

---

### 9. Metaso/秘塔（`metaso.cn`）
| 路由名 | `mode` | `engineType` |
|--------|--------|-------------|
| `metaso` → 默认转为 `detail` | `detail` | `""` |
| `concise` | `concise` | `""` |
| `detail` | `detail` | `""` |
| `research` | `research` | `""` |
| `concise-scholar` | `concise` | `"scholar"` |
| `detail-scholar` | `detail` | `"scholar"` |
| `research-scholar` | `research` | `"scholar"` |

---

### 10. Hailuo/海螺AI（`hailuoai.com`）
| 路由名 | 实际请求 |
|--------|---------|
| `hailuo` | `{"characterID": "1"}` |

> 海螺网页端不区分变体，走统一对话模型

---

### 11. Jimeng/即梦（`jimeng.jianying.com`）— **仅图像生成**
| 路由名 | 实际底层 `model` 参数 |
|--------|----------------------|
| `jimeng` | `high_aes_general_v30l:general_v3.0_18b` |
| `jimeng-3.0` | `high_aes_general_v30l:general_v3.0_18b` |
| `jimeng-2.1` | `high_aes_general_v21_L:general_v2.1_L` |
| `jimeng-2.0-pro` | `high_aes_general_v20_L:general_v2.0_L` |
| `jimeng-2.0` | `high_aes_general_v20:general_v2.0` |
| `jimeng-1.4` | `high_aes_general_v14:general_v1.4` |
| `jimeng-xl-pro` | `text2img_xl_sft` |

---

### 12. LongCat/龙猫（`longcat.chat`）
| 路由名 | `chatType` | 请求中 `model` |
|--------|-----------|-------------|
| `longcat` | `"1"` | `"LongCat"` |
| `longcat-think` | `"think"` | `"LongCat"` |
| `longcat-search` | `"search"` | `"LongCat"` |

---

### 13. SCNet/超算中心（`scnet.cn`）
| 路由名 | 实际 `modelId` |
|--------|-------------|
| `scnet` | `520` |
| `scnet-think` | `520` + `thinkingEnable: true` |
| `deepseek-v4-flash` | `520` |
| `deepseek-v4-pro` | `510` |
| `qwen3-235b` | `120` |
| `qwen3-235b-thinking` | `18` |
| `qwen3-30b` | `17` |
| `minimax-m2.5` | `410` |

---

### 14. Z.ai/智谱国际版（`chat.z.ai`）
| 路由名 | 实际 `model` 字段 |
|--------|-----------------|
| `zai` | `GLM-5-Turbo` |
| `zai-turbo` | `GLM-5-Turbo` |
| `zai-think` | `GLM-5.1` |

---
