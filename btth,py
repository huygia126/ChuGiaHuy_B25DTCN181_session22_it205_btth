import logging

logging.basicConfig(
    level=logging.DEBUG,
    format="%(asctime)s - %(levelname)s - %(message)s"
)
logger = logging.getLogger(__name__)

devices_list = [
        {"id": "M01", "location": "Mechanical Shop A", "old_index": 1000, "new_index": 1500, "status": "Normal"},
        {"id": "M02", "location": "Mechanical Shop B", "old_index": 2000, "new_index": 8000, "status": "Normal"},
        {"id": "M03", "location": "Assembly Line C", "old_index": 500, "new_index": 12000, "status": "Overload"},
    ]


def display(devices_list):
    logger.debug(f"Đang hiển thị danh sách {len(devices_list)} thiết bị")
    if not devices_list:
        print("Hệ thống hiện chưa có thiết bị giám sát nào!")
        return

    header = f"{'MÃ THIẾT BỊ':<12} | {'VỊ TRÍ PHÂN XƯỞNG':<20} | {'CHỈ SỐ CŨ':>10} | {'CHỈ SỐ MỚI':>10} | {'TRẠNG THÁI':<10}"
    print(header)
    print("-" * len(header))
    for device in devices_list:
        print(f"{device['id']:<12} | {device['location']:<20} | {device['old_index']:>10} | {device['new_index']:>10} | {device['status']:<10}")
    logger.info("[Thành công]: Đã hiển thị danh sách thiết bị")

def update(devices_list):
    logger.debug("Bắt đầu cập nhật chỉ số điện tiêu thụ")
    if not devices_list:
        print("Hệ thống hiện chưa có thiết bị giám sát nào!")
        return

    device_id = input("Nhập mã thiết bị cần cập nhật chỉ số: ").strip()

    target_device = None
    for device in devices_list:
        if device['id'] == device_id:
            target_device = device
            break

    if target_device is None:
        print("[Lỗi] (ERR-E01): Mã thiết bị này không tồn tại trong danh sách hệ thống!")
        logger.error(f"[Lỗi]: Không tìm thấy thiết bị có mã {device_id}")
        return

    old_index = None
    while old_index is None:
        try:
            value = float(input("Nhập chỉ số cũ: "))
            if value < 0:
                print("[Lỗi] (ERR-E03): Định dạng không hợp lệ! Chỉ số điện phải là số lớn hơn hoặc bằng 0!")
                logger.error("[Lỗi]: Kỹ thuật viên nhập sai định dạng số tại ô chỉ số cũ")
                continue
            old_index = value
        except ValueError:
            print("[Lỗi] (ERR-E03): Định dạng không hợp lệ! Chỉ số điện phải là số lớn hơn hoặc bằng 0!")
            logger.error("[Lỗi]: Kỹ thuật viên nhập sai định dạng số tại ô chỉ số cũ")

    new_index = None
    while new_index is None:
        try:
            value = float(input("Nhập chỉ số mới: "))
            if value < 0:
                print("[Lỗi] (ERR-E03): Định dạng không hợp lệ! Chỉ số điện phải là số lớn hơn hoặc bằng 0!")
                logger.error("[Lỗi]: Kỹ thuật viên nhập sai định dạng số tại ô chỉ số mới")
                continue
            if value < old_index:
                print("[Lỗi] (ERR-E02): Số liệu lỗi! Chỉ số mới không được nhỏ hơn chỉ số cũ!")
                logger.error("[Lỗi]: Chỉ số mới nhỏ hơn chỉ số cũ")
                continue
            new_index = value
        except ValueError:
            print("[Lỗi] (ERR-E03): Định dạng không hợp lệ! Chỉ số điện phải là số lớn hơn hoặc bằng 0!")
            logger.error("[Lỗi]: Kỹ thuật viên nhập sai định dạng số tại ô chỉ số mới")

    target_device['old_index'] = old_index
    target_device['new_index'] = new_index

    print(f"[Thành công]: Đã check-in số liệu cho thiết bị {device_id}")
    logger.info(f"[Thành công]: Đã check-in số liệu cho thiết bị {device_id}")


def alert_status(devices_list):
    logger.debug("Bắt đầu kiểm tra trạng thái cảnh báo quá tải")
    if not devices_list:
        print("Hệ thống hiện chưa có thiết bị giám sát nào!")
        return

    device_id = input("Nhập mã thiết bị cần kiểm tra cảnh báo: ").strip()
    target_device = None
    for device in devices_list:
        if device['id'] == device_id:
            target_device = device
            break

    if target_device is None:
        print("[Lỗi] (ERR-E01): Mã thiết bị này không tồn tại trong danh sách hệ thống!")
        logger.error(f"[Lỗi]: Không tìm thấy thiết bị có mã {device_id}")
        return
    consumption = target_device['new_index'] - target_device['old_index']

    if consumption > 5000:
        if target_device['status'] == "Normal":
            target_device['status'] = "Overload"
            print(f"[Thành công]: Thiết bị {device_id} đã được chuyển sang trạng thái OVERLOAD")
            logger.warning(f"[Cảnh báo]: Thiết bị {device_id} đã vượt ngưỡng tiêu thụ an toàn, chuyển sang OVERLOAD!")
        else:
            print("[Lỗi] (ERR-E04): Thao tác bị hủy! Thiết bị này đã được kích hoạt trạng thái OVERLOAD từ trước!")
            logger.error(f"[Lỗi]: Thiết bị {device_id} đã ở trạng thái OVERLOAD từ trước")
    else:
        print(f"Thiết bị {device_id} đang hoạt động trong ngưỡng an toàn (Normal).")
        logger.info(f"Thiết bị {device_id} đang ở mức tiêu thụ an toàn")


def energy_costs(devices_list):
    logger.debug(f"Đang tính toán chi phí năng lượng cho {len(devices_list)} thiết bị")
    if not devices_list:
        return (0.0, 0.0, 0.0)
    total_kwh = 0.0
    for device in devices_list:
        total_kwh += device['new_index'] - device['old_index']

    base_price = 3000
    total_amount = total_kwh * base_price
    if total_kwh >= 50000:
        discount_percent = 3.0
    else:
        discount_percent = 0.0
    total_after_discount = total_amount * (1 - discount_percent / 100)
    return (total_kwh, discount_percent, total_after_discount)



if __name__ == "__main__":
    while True:
        print("\n===== HỆ THỐNG GIÁM SÁT TIÊU HAO NĂNG LƯỢNG =====")
        print("1. Xem danh sách thiết bị giám sát")
        print("2. Cập nhật chỉ số điện tiêu thụ (Check-in số liệu)")
        print("3. Kích hoạt trạng thái cảnh báo quá tải")
        print("4. Tính tổng lượng điện & Chi phí năng lượng")
        print("5. Thoát chương trình")

        try:
            choice = int(input("Nhập lựa chọn của bạn (1-5): "))
        except ValueError:
            print("[Lỗi] (ERR-E05): Lựa chọn sai! Vui lòng nhập đúng số thứ tự chức năng từ 1 đến 5!")
            logger.error("[Lỗi]: Người dùng nhập ký tự không phải số ở Menu chính")
            continue

        match choice:
            case 1:
                display(devices_list)
            case 2:
                update(devices_list)
            case 3:
                alert_status(devices_list)
            case 4:
                total_kwh, discount_percent, total_after_discount = energy_costs(devices_list)
                print(f"\nTổng lượng điện tiêu thụ: {total_kwh:,.2f} kWh")
                print(f"Phần trăm chiết khấu áp dụng: {discount_percent:.1f}%")
                print(f"Tổng tiền điện sau chiết khấu: {total_after_discount:,.2f} VND")
                logger.info("[Thành công]: Đã tính toán và hiển thị báo cáo tài chính năng lượng")
            case 5:
                print("Thoát chương trình")
                logger.info("Người dùng thoát chương trình")
                break
            case _:
                print("[Lỗi] (ERR-E05): Lựa chọn sai! Vui lòng nhập đúng số thứ tự chức năng từ 1 đến 5!")
                logger.error("[Lỗi]: Người dùng nhập số ngoài dải [1,5] ở Menu chính")
