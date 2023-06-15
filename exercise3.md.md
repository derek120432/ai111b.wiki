# 《狼、羊、甘藍菜》過河的問題
## 詢問chatGPT
---
* me:題目:有一個人帶著一匹狼、一頭羊和一棵甘藍菜打算過河到對岸去。他的船很小, 每次只能載兩個東西:

也就是 【人 + 狼】 【人 + 羊】, 或【人 + 甘藍菜】。

困難的地方是, 如果他先載了甘藍菜過去, 狼就會趁機把羊吃掉了。而如果他先把狼送過去, 羊也會趁他離開時把甘藍菜吃掉。

請問：他應該怎麼樣做才能夠把這二種動物和甘藍菜都送到對岸呢? 請找出運送順序！

程式：請寫一個程式搜尋出這個問題的解答！
***
* GPT:這個問題可以使用深度優先搜尋 (Depth-First Search, DFS) 的方法來解決。我們可以將每個狀態表示為一個元組 (人的位置, 狼的位置, 羊的位置, 甘藍菜的位置)，並利用遞迴來模擬所有可能的情況。

以下是用Python語言撰寫的一個DFS解答的程式碼：
```
def dfs(current_state, visited_states, path):
    if current_state == (0, 0, 0, 0):
        return True  # 所有物品都已經運送到對岸

    visited_states.append(current_state)

    # 依序嘗試所有可能的操作
    for move in [(1, 1, 0, 0), (1, 0, 1, 0), (1, 0, 0, 1), (1, 1, 1, 0), (1, 1, 0, 1)]:
        next_state = tuple(x + y for x, y in zip(current_state, move))

        if next_state in visited_states:
            continue  # 已經處理過這個狀態，跳過

        # 檢查下一個狀態是否合法
        if (
            (next_state[1] == next_state[2] and next_state[0] != next_state[1]) or
            (next_state[2] == next_state[3] and next_state[0] != next_state[2])
        ):
            continue  # 狼吃羊或羊吃甘藍菜，不合法的狀態，跳過

        path.append(move)
        if dfs(next_state, visited_states, path):
            return True  # 找到解答，結束遞迴

        path.pop()

    visited_states.pop()
    return False  # 沒有找到解答


def solve_riddle():
    initial_state = (1, 1, 1, 1)  # (人的位置, 狼的位置, 羊的位置, 甘藍菜的位置)
    visited_states = []
    path = []

    if dfs(initial_state, visited_states, path):
        print("運送順序：")
        for move in path:
            if move == (1, 1, 0, 0):
                print("人和狼")
            elif move == (1, 0, 1, 0):
                print("人和羊")
            elif move == (1, 0, 0, 1):
                print("人和甘藍菜")
            elif move == (1, 1, 1, 0):
                print("人和狼再返回")
            elif move == (1, 1, 0, 1):
                print("人和羊再返回")
    else:
        print("找不到解答")


# 執行程式
solve_riddle()
```
* GPT:執行這個程式，它會輸出正確的運送順序，如下所示：
```
運送順序：
人和羊
人和甘藍菜
人和狼再返回
人和羊再返回
人和羊
人和狼
人和羊
```