# CHUNKS_MANIFEST · givegpt.rar · base64 分块（8 块）

**目标文件**：`givegpt.rar`，46997 字节，SHA-256 `f8ad42c0295c345821e98d0a4b0906511cb8bc0deeddf7902d101eeb8cdf3dbd`。
**拼法**：按 part01 → part08 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 62664 个字符的 base64 串；`base64.b64decode(...)` 后应为 46997 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `928630bd371342eaa98440fbbe3965254e2a4fa565a5106755ec724f70eabb61` | 6000 | `3b6a7e56812a6b619e3df602c29ea8491c5da2bf6a1d852970df2129f8df708e` |
| `part02.txt` | 8000 | `418e7955ed37e58da2431a9816cd9a0954ab58f8cf53e6a54c48e97b39c53d87` | 6000 | `1299506f108051c5e642f4bdb8577b0e94873d5fa19de8306869580cf47c22a7` |
| `part03.txt` | 8000 | `df8e7cda0cf6d0bc5db3bc09747c59da23ce0fabbc2c946773e85c4c68b5dd2f` | 6000 | `da820e00e923b861d3b9eb11ef94a526405da69d6d4403b065393d1a989da40f` |
| `part04.txt` | 8000 | `165e63b86a59ff10e2873e098f6c629890b91667d55436e9dbdbb0355cb7ace6` | 6000 | `bad1d76bf563b85aff7e2a3b1adb26b3e38f526dd51ce29118a1a95bd8e1cd52` |
| `part05.txt` | 8000 | `ba7a1f6245e189f4de1f9d41d8ed35b34cd955dce2de1abb97a26de0b9130e4b` | 6000 | `91737a0efe3f39d79785601c6acf7e529666f282eb5014af426b3c4ed1f43b24` |
| `part06.txt` | 8000 | `5d07d55ac8b1d5a00dcad57bd820e73e22a95daaafcf5ded6c0f951f1c3e1b51` | 6000 | `9d4f215c368d9f6bd2180e7baa32461e3dcf5e979d2ac305596ef53c4a764e1d` |
| `part07.txt` | 8000 | `b32a0ec7ff1069c82b35a54f41fafbc1447c20e6f83838fa70b215624fb332eb` | 6000 | `18e9a1793d12c1552df2717467ba3146ae5f4e8d45e603dfa351442e89390a33` |
| `part08.txt` | 6664 | `8064217401b380a8265045a3059756b0b703171b0540ccdaed0c16c0ca42809e` | 4997 | `1946386b09bb460e585d1d868e677500563a22d3ac608707578f453752631cda` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "928630bd371342eaa98440fbbe3965254e2a4fa565a5106755ec724f70eabb61", "decoded_bytes": 6000, "decoded_sha256": "3b6a7e56812a6b619e3df602c29ea8491c5da2bf6a1d852970df2129f8df708e"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "418e7955ed37e58da2431a9816cd9a0954ab58f8cf53e6a54c48e97b39c53d87", "decoded_bytes": 6000, "decoded_sha256": "1299506f108051c5e642f4bdb8577b0e94873d5fa19de8306869580cf47c22a7"}, {"part": "part03.txt", "chars": 8000, "text_sha256": "df8e7cda0cf6d0bc5db3bc09747c59da23ce0fabbc2c946773e85c4c68b5dd2f", "decoded_bytes": 6000, "decoded_sha256": "da820e00e923b861d3b9eb11ef94a526405da69d6d4403b065393d1a989da40f"}, {"part": "part04.txt", "chars": 8000, "text_sha256": "165e63b86a59ff10e2873e098f6c629890b91667d55436e9dbdbb0355cb7ace6", "decoded_bytes": 6000, "decoded_sha256": "bad1d76bf563b85aff7e2a3b1adb26b3e38f526dd51ce29118a1a95bd8e1cd52"}, {"part": "part05.txt", "chars": 8000, "text_sha256": "ba7a1f6245e189f4de1f9d41d8ed35b34cd955dce2de1abb97a26de0b9130e4b", "decoded_bytes": 6000, "decoded_sha256": "91737a0efe3f39d79785601c6acf7e529666f282eb5014af426b3c4ed1f43b24"}, {"part": "part06.txt", "chars": 8000, "text_sha256": "5d07d55ac8b1d5a00dcad57bd820e73e22a95daaafcf5ded6c0f951f1c3e1b51", "decoded_bytes": 6000, "decoded_sha256": "9d4f215c368d9f6bd2180e7baa32461e3dcf5e979d2ac305596ef53c4a764e1d"}, {"part": "part07.txt", "chars": 8000, "text_sha256": "b32a0ec7ff1069c82b35a54f41fafbc1447c20e6f83838fa70b215624fb332eb", "decoded_bytes": 6000, "decoded_sha256": "18e9a1793d12c1552df2717467ba3146ae5f4e8d45e603dfa351442e89390a33"}, {"part": "part08.txt", "chars": 6664, "text_sha256": "8064217401b380a8265045a3059756b0b703171b0540ccdaed0c16c0ca42809e", "decoded_bytes": 4997, "decoded_sha256": "1946386b09bb460e585d1d868e677500563a22d3ac608707578f453752631cda"}]
```

