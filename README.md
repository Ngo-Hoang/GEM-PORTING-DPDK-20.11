# PMD Net GEM - DPDK Virtual Device Driver (UIO Based)

Tài liệu này cung cấp cái nhìn tổng quan về kiến trúc và chức năng của từng thành phần trong mã nguồn Driver PMD (Poll Mode Driver) dành cho bộ điều khiển **Cadence Gigabit Ethernet MAC (GEM)** trên nền tảng Xilinx Zynq UltraScale+ (ZCU102/ZCU111). Driver hoạt động trong không gian người dùng (User-space) thông qua cơ chế `uio_pdrv_genirq` của Linux.

---

## Tác giả (Contribution)

* **Porting**: Sinh viên **Ngô Viết Huy Hoàng**
* **Mục tiêu dự án**: Nghiên cứu, xây dựng và porting thành công driver DPDK cho phần cứng Cadence GEM nhằm tối ưu hóa hiệu năng truyền nhận gói tin tốc độ cao (Data Plane) so với driver mạng mặc định của Linux kernel.

---

## Sơ đồ cấu trúc và Nhiệm vụ của từng File

### 1. File cấu hình & Build hệ thống
* **`meson.build`**: Khai báo danh sách các file mã nguồn (`.c`) và file tiêu đề (`.h`) để tích hợp vào hệ thống build chung của DPDK Framework.
* **`version.map`**: Định nghĩa phạm vi hiển thị (visibility) của các hàm bên trong driver. Hiện tại đang ẩn toàn bộ hàm nội bộ (`local: *;`) để tránh xung đột ký hiệu.

### 2. Core Driver & Quản lý vòng đời thiết bị
* **`gem_ethdev.h`**: Định nghĩa cấu trúc dữ liệu cốt lõi `struct gem_adapter` chứa trạng thái MMIO, thông tin PHY. Đồng thời triển khai các hàm đọc/ghi MDIO và hàm khởi tạo PHY (`gem_phy_init`) đàm phán tốc độ (Auto-Negotiation).
* **`gem_ethdev.c`**: File trung tâm của driver.
    * Đăng ký Driver ảo bằng macro `RTE_PMD_REGISTER_VDEV`.
    * Thực hiện hàm `gem_probe` để parse các tham số đầu vào (`configPhy`, `loopback`).
    * Ánh xạ bộ nhớ MMIO từ file thiết bị UIO (`/dev/uioX`).
    * Cài đặt cấu trúc `eth_dev_ops` (các hàm điều khiển: start, stop, configure, link_update, stats).
    * **Đặc biệt**: Chứa logic khởi tạo **Dummy TX Queue 0** nhằm đánh lừa phần cứng tránh lỗi DMA khi chạy đa hàng đợi (multi-queue).

### 3. Cơ chế Vận chuyển Gói tin (Data Plane)
* **`gem_rxtx.h`**: Định nghĩa cấu trúc mô tả phần cứng **Buffer Descriptor (`struct gem_bd`)** theo chuẩn tài liệu kỹ thuật UG1087 của Xilinx. Định nghĩa các macro xử lý cờ `USED`, `WRAP`, `SOF`, `EOF` của cả 2 chiều RX và TX.
* **`gem_rxtx.c`**: Nơi xử lý trực tiếp dòng dữ liệu tốc độ cao (Data Path).
    * `gem_rx_queue_setup` / `gem_tx_queue_setup`: Cấp phát các vùng nhớ vật lý liên tục (`rte_memzone_reserve_aligned`) cho vòng Ring chứa Descriptor, liên kết cấu trúc mbuf của DPDK với phần cứng.
    * `gem_xmit_pkts`: Hàm truyền gói tin. Quét giải phóng (reclaim) BD cũ, nạp mbuf mới, dọn Cache Line CPU (`gem_cache_clean`) và "gõ cửa" phần cứng (`GEM_NWCTRL_TX_START`) để kích hoạt DMA.
    * `gem_recv_pkts`: Hàm nhận gói tin bằng cơ chế Poll Mode. Liên tục kiểm tra bit `USED` trên RAM, thu hồi dữ liệu mbuf, hủy hiệu lực Cache (`gem_cache_invalidate`) để CPU đọc trực tiếp từ RAM, sau đó nạp mbuf mới để trả quyền cho DMA.

### 4. Giao tiếp Phần cứng & Tiện ích
* **`gem_hw.h`**: Định nghĩa toàn bộ sơ đồ địa chỉ thanh ghi của Cadence GEM (như `GEM_NWCTRL`, `GEM_NWCFG`, `GEM_DMACFG`, `GEM_TXQBASE`,...). Khai báo inline 2 hàm thao tác với bộ nhớ Cache hệ thống hết sức quan trọng trên kiến trúc ARM64: `gem_cache_clean` (đẩy cache xuống RAM) và `gem_cache_invalidate` (xóa cache để ép đọc từ RAM).
* **`gem_hw.c`**: Hiện thực hóa việc tương tác trực tiếp với Kernel thông qua hệ thống tệp `/sys/class/uio` nhằm tìm kiếm ID thiết bị (`find_uio_device`), lấy kích thước MMIO, mở file và thực hiện hàm `mmap` thiết bị. Triển khai hàm `gem_hw_reset` để "kéo phanh khẩn cấp" dừng hoàn toàn các hoạt động DMA zombie trước khi cấu hình lại thiết bị.
* **`gem_log.h`**: Định nghĩa macro `PMD_LOG` bọc quanh hệ thống log của DPDK (`rte_log`), giúp dễ dàng bật tắt và truy vết các thông tin debug theo tên hàm thực thi.

---
