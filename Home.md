Welcome to the S111140-203-final.ipynb wiki!
# 讀取十進位整數
decimal_number = int(input("請輸入十進位正整數: "))

# 轉換成八進位、十六進位和二進位表示法
octal_representation = oct(decimal_number)
hexadecimal_representation = hex(decimal_number)
binary_representation = bin(decimal_number)

# 輸出結果
print("八進位表示法:", octal_representation)
print("十六進位表示法:", hexadecimal_representation)
print("二進位表示法:", binary_representation)


# 讀取英文名稱
name = input()

# 讀取7天的花費
expenses = [int(input()) for _ in range(7)]

# 格式化輸出
formatted_output = f"{name:<8}{expenses[0]:>5}  {expenses[1]:>5}  {expenses[2]:>5}  {expenses[3]:>5}  {expenses[4]:>5}  {expenses[5]:>5}  {expenses[6]:>5}"

# 輸出結果
print(formatted_output)

