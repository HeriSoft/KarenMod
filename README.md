# Karen Mod

**English** | [Tiếng Việt](#tiếng-việt)

A mod loader for **offline single-player games** on Windows 10/11 (64-bit). Pick a game, download its mod, start the game and press one button.

**[⬇ Download Karen Mod v1.1.0](https://github.com/HeriSoft/KarenMod/releases/download/v1.1.0/KarenMod-1.1.0.exe)**

<sub>SHA-256: `80f35b26e6f8f39c2d065e35f61c3d68a34b4d26f5dae77971cf34044be75db8`</sub>

## Supported games

| Game | Version | Features |
|---|---|---|
| AssaultCube | 1.3.0.2 | Lock health, armour, ammo and grenades, no recoil, bot list and on-screen boxes. Bot matches only |
| The Flame in the Flood | Windows 64-bit | Lock survival stats and raft health, no food spoilage, durability, item uses, wildlife boxes |
| GTA V Enhanced | 1.0.1158.16 | Money, ammo, wanted level, god mode. Story mode only, BattlEye off |
| GTA San Andreas | Steam (gta-sa.exe) | Separate control window, windowed mode, lock health/armour, infinite ammo, money, wanted level, weather and weapon cheats, territories, teleport to map marker, police outfits and allies |
| Aksun | Steam/offline (Aksun.exe) | Separate control window, god mode, lock health, infinite stamina, infinite Divine Power (endless Awaken), Blood Shards, Dice, Anvil Stones and permanent resources |
| Plants vs. Zombies GOTY | 1.2.0.1073 | Set sun, free planting, no seed cooldown, zombie boxes |
| Neighbours back From Hell | Windows 64-bit | Infinite lives, silent Woody, full rage bar, game speed |
| Yu-Gi-Oh! Forbidden Memories | PS1 USA (SLUS-01411), DuckStation | Lock LP, win now, Starchips, all 722 cards |
| Mega Man X5 | PS1 USA (SLUS-01334), DuckStation | Infinite health, lives and weapon energy, unlock weapons, freeze countdown, stage warp |

The app always shows the current list. Other game versions may not work. Games, emulators and BIOS files are not included.

## How to use

1. Put `KarenMod-1.1.0.exe` in a folder you can write to (not `Program Files`) and open it.
2. Select a game and press **Download**.
3. Start the game and load into a level.
4. Press **Inject** (menu inside the game) or **Run tool** (separate window).
5. Most in-game menus open and close with **INSERT**. The controls for each game are listed in the app.

**Save your game first.** A mod can crash the game.

## Free and Pro

| | Free | Pro |
|---|---|---|
| Different games per month | 10 | Unlimited |
| Download the same game again | Does not count | Unlimited |
| Request a game mod | No | Yes |

Press the **Free** button at the bottom left to enter a Pro key. **Voice Studio Pro keys work in Karen Mod.** A key is tied to one PC.

## Updates

Karen Mod checks this repository when it starts and downloads new versions by itself. An update is installed only if its digital signature is valid, and every mod is verified before it runs.

## Safety and privacy

- **Never use it in online games or with anti-cheat software running.** The app refuses to inject when it finds an anti-cheat that the mod lists.
- Windows SmartScreen or antivirus may warn you: the app is not code-signed and it injects DLLs. Download only from this page and compare the SHA-256.
- The app sends a hashed machine ID, your Pro key and license token (if any), the games you download, and your mod requests to the license server. **This connection uses HTTP and is not encrypted**, so avoid entering your key on public Wi-Fi.

## Troubleshooting

| Problem | Solution |
|---|---|
| No games in the list | Check your internet connection, then press **Reload** |
| Could not open the game | Run Karen Mod as Administrator |
| Mod files were modified | Download the mod again. Your antivirus may have changed the file |
| This key is already used on another PC | Contact the seller to reset the key |
| Cannot write the update | Move the app to another folder |

---

## Tiếng Việt

Karen Mod là trình nạp mod cho **game offline chơi đơn** trên Windows 10/11 (64-bit). Danh sách game và phiên bản hỗ trợ xem ở [bảng trên](#supported-games).

### Cách dùng

1. Đặt `KarenMod-1.1.0.exe` vào thư mục ghi được (không đặt trong `Program Files`) rồi mở lên.
2. Chọn game, bấm **Download**.
3. Mở game và vào màn chơi.
4. Bấm **Inject** (menu trong game) hoặc **Run tool** (cửa sổ riêng).
5. Phần lớn menu trong game mở/đóng bằng **INSERT**. Phím của từng game có ghi trong app.

**Hãy save game trước**, vì mod có thể làm game bị tắt ngang.

### Free và Pro

- **Free:** dùng 2 game khác nhau mỗi tháng (tải hoặc chạy mod đều tính; dùng lại cùng game không trừ thêm lượt). Free cần có mạng khi chạy mod.
- **Pro:** không giới hạn số game và được gửi yêu cầu làm mod.
- Bấm nút **Free** ở góc dưới bên trái để nhập key. **Key Pro của Voice Studio dùng được luôn.** Mỗi key gắn với một máy.

### Lưu ý

- **Không dùng cho game online hoặc khi đang bật anti-cheat.**
- App tự cập nhật từ trang này và chỉ cài bản có chữ ký số hợp lệ.
- SmartScreen hoặc antivirus có thể cảnh báo, vì app chưa có chứng chỉ ký và có chức năng nạp DLL. Chỉ tải từ trang này và đối chiếu SHA-256.
- App gửi mã máy đã băm, key và token Pro (nếu có), game bạn tải và yêu cầu mod tới server bản quyền qua **HTTP không mã hóa**. Không nên nhập key khi dùng Wi-Fi công cộng.

---

Karen Mod is not affiliated with or endorsed by any game publisher. All trademarks belong to their owners.

Uses [Dear ImGui](https://github.com/ocornut/imgui) (MIT, see [LICENSE-imgui.txt](LICENSE-imgui.txt)).
