> ## Python
>>heapq

## heap 생성 및 요소 추가
```py
import heapq

heap = []
heapq.heappush(heap, 50)
heapq.heappush(heap, 10)
heapq.heappush(heap, 20)

print(heap)
```

## 만들어진 list를 heapq 로 변환
```py
heap2 = [50 ,10, 20]
heapq.heapify(heap2)

print(heap2)
```
## heapq에서의 요소 삭제는 `heappop`
```py
result = heapq.heappop(heap)

print(result)
print(heap)
```

## 리스트를 max_heapq 로 만들고 최대값을 반환해보기
```py
heap_items = [1,3,5,7,9]

max_heap = []
for item in heap_items:
  heapq.heappush(max_heap, (-item, item))

print(max_heap[1])
// 9
```