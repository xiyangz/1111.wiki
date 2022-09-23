```python
def sum_sub(a_list, b_list, last_pre_1_rlt, need_pre_1):
    if len(a_list) > len(b_list):
        for _ in range(len(a_list) - len(b_list)):
            if not last_pre_1_rlt:
                b_list.append(0)
            else:
                b_list.insert(0, 0)
    else:
        for _ in range(len(b_list) - len(a_list)):
            if not last_pre_1_rlt:
                a_list.append(0)
            else:
                a_list.insert(0, 0)

    c_list = []
    for a_item, b_item in zip(a_list, b_list):
        s = a_item + b_item
        if need_pre_1:
            s += 1
            need_pre_1 = False
        if s > 9:
            need_pre_1 = True
            s -= 10
        c_list.append(chr(ord('0') + s))
    end_index = len(c_list)
    if not last_pre_1_rlt:
        if need_pre_1:
            c_list.append(chr(ord('0') + 1))
            end_index += 1
        for i in range(len(c_list) - 1, -1, -1):
            if c_list[i] == '0' and i != 0:
                end_index = i
            else:
                break
        c_list = c_list[:end_index]
    c_list.reverse()
    rlt_str = ''.join(c_list[:end_index])
    return rlt_str, need_pre_1


def sum_main(a, b):
    a_dot_front_list = []  # 小数点前的数
    a_dot_behind_list = []  # 小数点后的数
    for i in range(len(a)):
        if a[i] == '.':
            break
        a_dot_front_list.append(ord(a[i]) - ord('0'))
    a_dot_front_list.reverse()  # 倒置
    if '.' in a:
        for i in range(len(a)-1, -1, -1):
            if a[i] == '.':
                break
            a_dot_behind_list.append(ord(a[i]) - ord('0'))

    b_dot_front_list = []  # 小数点前的数
    b_dot_behind_list = []  # 小数点后的数
    for i in range(len(b)):
        if b[i] == '.':
            break
        b_dot_front_list.append(ord(b[i]) - ord('0'))
    b_dot_front_list.reverse()  # 倒置
    if '.' in b:
        for i in range(len(b) - 1, -1, -1):
            if b[i] == '.':
                break
            b_dot_behind_list.append(ord(b[i]) - ord('0'))

    if len(a_dot_behind_list) != 0 or len(b_dot_behind_list) != 0:
        dot_behind_rlt, need_pre_1 = sum_sub(a_dot_behind_list, b_dot_behind_list, True, False)
    else:
        need_pre_1 = False
        dot_behind_rlt = None
    if len(a_dot_front_list) != 0 or len(b_dot_front_list) != 0:
        dot_front_rlt, _ = sum_sub(a_dot_front_list, b_dot_front_list, False, need_pre_1)
    else:
        if need_pre_1:
            dot_front_rlt = '1'
        else:
            dot_front_rlt = '0'
    if dot_behind_rlt is not None:
        rlt = dot_front_rlt + '.' + dot_behind_rlt
    else:
        rlt = dot_front_rlt
    print(rlt)
    return rlt


sum_main('123', '1')


```