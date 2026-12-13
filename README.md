def unique(s, arr):
    
    for char in s:
        if s.count(char) < 2:
            arr.append(char)
            return arr
    return -1

s = input()
arr = []

result = unique(s, arr)
if result != -1:
    print(*arr)
else:
    print(-1)
