# Advent Of Code 2026 Challenge

## Challenges 

### Day 1

[Challenge](https://adventofcode.com/2026/day/1)

Solution: 

Part One

```
numbers = [
    387, 942, 945, 912, 874, 435, 985, 665, 882, 363, 602, 785, 321, 682, 901,
    149, 639, 645, 912, 504, 882, 878, 812, 158, 104, 699, 986, 548, 194, 113,
    347, 277, 856, 183, 269, 412, 678, 959, 609, 452, 121, 583, 368, 665, 309,
    521, 238, 758, 573, 251, 424, 173, 209, 429, 656, 107, 736, 895, 541, 796,
    684, 149, 958, 480, 141, 967, 609, 765, 378, 583, 110, 714, 810, 744, 132...
]

duplicates = {}
for i in numbers:
    if i in duplicates:
        duplicates[i] = duplicates[i] + 1
    else:
        duplicates[i] = 1

biggest = max(duplicates.values())


ranking = sorted(duplicates.items(), key=lambda pair: pair[1], reverse=True)
top3 = ranking[:3]

most_common_nums = []
for number, count in top3:
    most_common_nums.append(number)

final_number = 1
for number in most_common_nums:
    final_number = final_number * number

```

Part Two (only difference, rest as above) 

```
least_often_ranking = sorted(duplicates.items(), key=lambda pair: pair[1])
least3 = least_often_ranking[:3]
```

### Day 2

[Challenge](https://adventofcode.com/2026/day/2)

Solution: 

Part One

```
robots_program = 'brrgoooogrovgvrovoobovrroro...'

def count_distance(program: str) -> int:
    waypoints = 'roygbv'
    distance = 0
    current_position = 0

    for character in program:
        x = waypoints.index(character)
        steps = (x - current_position) % 6
        if steps == 0:
            steps = 6
        distance += steps
        current_position = x

    return distance
```
