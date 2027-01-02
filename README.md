# Bom Nhậu

Game nhậu góc nhìn từ trên cao, nhân vật hoạt hình đầu to, bối cảnh quán xá Việt Nam. Bạn vào quán, xếp hàng xin bàn, gọi món, nâng ly, giao lưu với bàn bên. Hết tiền thì xin bưng bê, hoặc nhận kèo đánh thuê cho Ông Trùm.

Game làm bằng Unreal Engine 5.9, toàn bộ bằng Blueprint. Hiện là bản chơi đơn đang phát triển.

![Màn hình chọn quán](docs/chon-quan.jpg)

## Hai quán để chọn

| Quán | Có gì | Giá một bữa |
|---|---|---|
| **Quán Lẩu Tự Lọ** | 4 tầng có thang máy, 31 bàn (tầng 1 có 7 bàn, tầng 2–4 mỗi tầng 8 bàn), sân khấu DJ và MC | 150.000đ (lẩu + 1 ly) |
| **Quán Bia Nhải Nhồm** | Bia cỏ, tự chọn ngồi vỉa hè hoặc trong quán, có Ông Trùm ở góc phố | 80.000đ (mồi + 1 ly) |

Nhấn **M** để đổi quán. Tên, ngoại hình, tiền và level được giữ nguyên.

Trước mỗi quán có bãi xe máy, ô tô và **Bác Bảo Vệ**. Lại gần thì bác chào và nhân vật của bạn tự đáp. Đang say mà lại gần, bác sẽ khuyên bạn để xe lại. Xe chỉ để trang trí, không lái được.

![Bác Bảo Vệ và bãi xe](docs/bai-xe.jpg)

## Khách quen của quán

Ngoài người chơi, trong quán còn có các nhân vật tự xếp hàng, ăn uống, tính tiền và tám chuyện với nhau. Chín vị khách mới, mỗi vị có ba câu thoại riêng:

![Khách quen của quán](docs/khach-quen.jpg)

| Nhân vật | Kiểu | Quán | Câu cửa miệng |
|---|---|---|---|
| **Tí Xe Ôm** | Tí | Lẩu | "Ăn xong ai về tui chở, tui uống trà đá thôi!" |
| **Tí Văn Phòng** | Tí | Lẩu | "Deadline tính sau, lẩu sôi rồi!" |
| **Tí Sống Ảo** | Tí | Lẩu | "Khoan đụng đũa! Để tui chụp cái đã!" |
| **Tí Gym** | Tí | Bia | "Nâng vại cũng là nâng tạ nha!" |
| **Ông Nội Tí** | Tí | Bia | "Hồi đó có hai hào một vại thôi con ạ!" |
| **Robot Bíp Bíp** | Người máy | Lẩu | "Bíp bíp! Phát hiện thịt bò chín tới!" |
| **Anh Trâu** | Con trâu | Lẩu | "Ụm bò... í lộn, ụm trâu!" |
| **Zíp Ngoài Hành Tinh** | Người ngoài hành tinh | Lẩu | "Trái Đất được tha, vì có món lẩu!" |
| **Ma Men** | Con ma | Bia | "Hù! Ai bỏ dở ly bia đó?" |

## Điều khiển

| Phím | Tác dụng |
|---|---|
| **W A S D** | Di chuyển |
| **Shift** | Lướt (hồi 1,3 giây) |
| **Space** | Nhảy |
| **E** | Tương tác: xin bàn, ngồi, gọi món, trả tiền, thang máy, nhận việc... |
| **R** | Uống ly kèm bữa hoặc mua thêm ly, khi đang ngồi và đã có món |
| **T** | Tip bồi bàn, khi có bồi bàn ở gần |
| **M** | Đổi quán |
| **Chuột trái** | Đấm, khi đang đánh nhau |
| **Giữ chuột phải** | Chặn đòn, khi đang đánh nhau |
| **Q** | Né, khi đang đánh nhau |

Dòng chữ ở cuối màn hình luôn cho biết lúc đó bấm được phím gì.

## Cách chơi

### 1. Tạo nhân vật

Lần đầu vào game, bạn đặt tên rồi chọn áo, màu da, tóc, mắt, mũi, râu, nón và kính. Muốn đổi về sau thì bấm **Sửa nhân vật** ở màn hình chọn quán.

![Tạo nhân vật](docs/tao-nhan-vat.jpg)

### 2. Đi nhậu

1. Gặp lễ tân để xin bàn. Đông khách thì phải xếp hàng. Ở quán bia, lễ tân sẽ hỏi bạn muốn ngồi vỉa hè hay trong quán.
2. Tìm đúng số bàn, ngồi xuống và gọi món.
3. Chờ bồi bàn mang món ra rồi uống. Bữa ăn kèm sẵn 1 ly, từ ly sau bấm **R** để mua, 10.000đ một ly.
4. Ăn xong thì đứng dậy, ra quầy thu ngân trả tiền.

Bạn cũng có thể cụng ly (10.000đ), trò chuyện hoặc mời bàn khác một chầu (50.000đ), và tip cho bồi bàn hay sân khấu.

### 3. Coi chừng say

- Mỗi ly làm tăng **độ say** và **mắc vệ sinh**. Level cao thì lâu say hơn, xem mục [Lên level](#5-lên-level).
- Càng say đi càng chậm, loạng choạng và hình ảnh càng nhòe. Cứ 30 giây thì tỉnh bớt một mức.
- Say tới mức 8 là nôn. Mắc vệ sinh tới 8/8 mà chưa kịp vào nhà vệ sinh thì... không kịp nữa.

### 4. Kiếm tiền

Bạn bắt đầu với **100.000đ**. Tiền được lưu lại khi tắt game.

**Bưng bê**: hỏi thu ngân để nhận một ca 2 phút.

- Khách gọi món thì ra bếp nhận rồi bưng đến đúng bàn, được 15.000đ mỗi món.
- Thỉnh thoảng khách tip thêm 5.000đ, 10.000đ hoặc 20.000đ. Mang ra nhanh thì dễ được tip hơn.
- Bưng nhầm bàn bị trừ 5.000đ, say làm đổ khay bị trừ 10.000đ. Say quá thì quán không nhận.
- Ăn xong mà thiếu tiền thì bưng bê để trả nợ.

**Đánh thuê**: gặp Ông Trùm ở quán Bia Nhải Nhồm để nhận kèo.

![Ông Trùm](docs/ong-trum.jpg)

| Đối thủ | Thắng lần đầu | Đánh lại |
|---|---|---|
| Tí Quỵt | 100.000đ | 50.000đ |
| Tí Sẹo | 200.000đ | 100.000đ |
| Tí Búa | 300.000đ | 150.000đ |

- Thắng đối thủ trước mới mở đối thủ sau. Thắng xong nhớ về gặp Ông Trùm lấy tiền.
- Khi đối thủ la "Đỡ nè!!!" là nó sắp đấm, hãy giữ **chuột phải** để chặn hoặc bấm **Q** để né.
- Chặn giảm khoảng 80% sát thương, nhưng lúc đang chặn thì đi chậm và không đấm được. Né đúng lúc thì không mất máu.
- Thua mất tối đa 50.000đ tiền thuốc. Chạy thật xa thì bỏ được kèo mà không mất tiền.
- Khi say, bạn đấm mạnh hơn nhưng dễ hụt hơn.

### 5. Lên level

Nhậu càng nhiều, trình độ càng cao. Level, danh xưng và thanh kinh nghiệm hiện ở góc trái màn hình, được lưu lại khi tắt game.

| Việc làm | Kinh nghiệm |
|---|---|
| Uống một ly | +10 |
| Cụng ly với bàn bên | +15 |
| Mời bàn bên một chầu | +30 |
| Trả tiền bữa nhậu | +50 |

| Level | Danh xưng | Kinh nghiệm cần có | Ly "không thấm" |
|---|---|---|---|
| 1 | Tiểu học | 0 | Không có |
| 2 | Tập đú | 100 | Mỗi 6 ly |
| 3 | Bợm nhậu | 300 | Mỗi 5 ly |
| 4 | Súc vật ép uống | 700 | Mỗi 4 ly |
| 5 | Minh chề | 1.500 | Mỗi 3 ly |
| 6 | Nát | 3.000 | Mỗi 2 ly |

Ly "không thấm" không làm tăng độ say, nhưng vẫn làm mắc vệ sinh.

## Mở project

Cần có Unreal Engine 5.9 và [Git LFS](https://git-lfs.com), vì file game được lưu bằng LFS.

```bash
git lfs install
git clone https://github.com/tunganh180700/game-nhau-nhet.git
```

Mở `BomNhau.uproject` rồi bấm **Play**.

## Đóng gói bản Windows

Trong Unreal Editor, chọn **Platforms > Windows > Shipping**, rồi bấm **Package Project**. Các map cần thiết đã được khai báo sẵn trong project.

Khi gửi cho người khác, hãy nén cả thư mục `Windows`, vì riêng file `BomNhau.exe` không chạy được. Máy chơi cần Windows 64-bit và card đồ họa hỗ trợ DirectX 12.

## Thư mục chính

| Đường dẫn | Nội dung |
|---|---|
| `Content/BomNhau/QuanTuDo` | Quán Lẩu Tự Lọ và các tầng |
| `Content/BomNhau/QuanBia` | Quán Bia Nhải Nhồm |
| `Content/BomNhau/NhanVat` | Tạo nhân vật, lưu dữ liệu, xương và chuyển động |
| `Content/BomNhau/Khach` | Khách trong quán và các câu trò chuyện |
| `Content/BomNhau/Khach/KhachMoi` | Chín vị khách quen: năm Tí và bốn nhân vật kiểu khác |
| `Content/BomNhau/BaoVe` | Bác Bảo Vệ và lời thoại, xe máy, ô tô |
| `Content/BomNhau/TiOngTrum` | Ông Trùm và đối thủ đánh thuê |
| `Content/BomNhau/UI` | Giao diện |
| `Content/TopDown/Blueprints/BP_TopDownCharacter` | Nhân vật người chơi và phần lớn luật chơi |
