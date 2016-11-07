#Week 7(2016/10/24)

#上課內容:SciTE與Leo的運用

data3 = open("w6_group.txt").read()

group = data3.splitlines()

result_g = []

registered = []

for line in group:

sline = line.split(",")[:-1]
[:-1]是刪除最後一位

for m in sline:

    result_g.append(m)
print(result_g)

data = open("w6_list.txt").read()

reistered = data.splitlines()[:-1]

print(registered)

for i in registered :

if i not in result_g:

    print(i)