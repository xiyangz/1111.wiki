```python
class Solution:
    def get_failed_msgs(self, msgs):
        record_map = {}
        cur_time = 0
        fail_msg_count = 0
        for sender, duration, length, receiver in msgs:
            if length > 1000:
                fail_msg_count += 1
                continue
            s_r_tuple = (sender, receiver)
            if s_r_tuple in record_map.keys():
                if cur_time - record_map[s_r_tuple] <= 60:
                    fail_msg_count += 1
                    continue
            cur_time += duration
            record_map[(sender, receiver)] = cur_time
        return fail_msg_count


```