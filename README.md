import random
import time
import os

def clear_screen():
    os.system('cls' if os.name == 'nt' else 'clear')

def roll_dice():
    """Lắc 3 viên xúc xắc"""
    return [random.randint(1, 6) for _ in range(3)]

def calculate_result(dice):
    total = sum(dice)
    is_triple = len(set(dice)) == 1  # Ba mặt giống nhau

    if is_triple:
        return total, "BÃO", "triple"
    elif 4 <= total <= 10:
        return total, "XỈU", "xiu"
    else:  # 11 <= total <= 17
        return total, "TÀI", "tai"

def print_dice(dice):
    """In xúc xắc đẹp"""
    dice_faces = {
        1: ["┌─────┐", "│     │", "│  ●  │", "│     │", "└─────┘"],
        2: ["┌─────┐", "│ ●   │", "│     │", "│   ● │", "└─────┘"],
        3: ["┌─────┐", "│ ●   │", "│  ●  │", "│   ● │", "└─────┘"],
        4: ["┌─────┐", "│ ● ● │", "│     │", "│ ● ● │", "└─────┘"],
        5: ["┌─────┐", "│ ● ● │", "│  ●  │", "│ ● ● │", "└─────┘"],
        6: ["┌─────┐", "│ ● ● │", "│ ● ● │", "│ ● ● │", "└─────┘"],
    }

    lines = [""] * 5
    for d in dice:
        face = dice_faces[d]
        for i in range(5):
            lines[i] += face[i] + "  "

    for line in lines:
        print(line)

def main():
    balance = 100000  # Số tiền khởi đầu
    history = []

    while True:
        clear_screen()
        print("=" * 50)
        print("           GAME TÀI XỈU - PYTHON")
        print("=" * 50)
        print(f"Số dư hiện tại: {balance:,} VNĐ")
        print("-" * 50)

        if history:
            print("Lịch sử 5 ván gần nhất:", " | ".join(history[-5:]))
            print("-" * 50)

        print("1. Cược TÀI")
        print("2. Cược XỈU")
        print("3. Cược BÃO (ba mặt giống nhau)")
        print("0. Thoát game")
        print("-" * 50)

        choice = input("Chọn cửa cược (0-3): ").strip()

        if choice == "0":
            print("\nCảm ơn bạn đã chơi! Tạm biệt.")
            break

        if choice not in ["1", "2", "3"]:
            print("Lựa chọn không hợp lệ!")
            time.sleep(1.5)
            continue

        try:
            bet = int(input("Nhập số tiền cược: ").replace(",", "").replace(".", ""))
            if bet <= 0 or bet > balance:
                print("Số tiền cược không hợp lệ!")
                time.sleep(1.5)
                continue
        except ValueError:
            print("Vui lòng nhập số!")
            time.sleep(1.5)
            continue

        # Hiệu ứng lắc xúc xắc
        print("\nĐang lắc xúc xắc", end="")
        for _ in range(5):
            print(".", end="", flush=True)
            time.sleep(0.3)
        print("\n")

        dice = roll_dice()
        total, result, result_type = calculate_result(dice)

        print_dice(dice)
        print(f"\nTổng điểm: {total} → {result}")

        # Xử lý thắng thua
        win = False
        if choice == "1" and result_type == "tai":
            win = True
        elif choice == "2" and result_type == "xiu":
            win = True
        elif choice == "3" and result_type == "triple":
            win = True
            bet *= 5  # Bão ăn x5

        if win:
            balance += bet
            print(f"\n🎉 BẠN THẮNG! +{bet:,} VNĐ")
            history.append(f"{result} (Thắng)")
        else:
            balance -= bet if choice != "3" else bet // 5
            print(f"\n😢 BẠN THUA! -{bet if choice != '3' else bet // 5:,} VNĐ")
            history.append(f"{result} (Thua)")

        print(f"Số dư mới: {balance:,} VNĐ")

        if balance <= 0:
            print("\nBạn đã hết tiền! Game over.")
            break

        input("\nNhấn Enter để chơi tiếp...")

if __name__ == "__main__":
    main()
