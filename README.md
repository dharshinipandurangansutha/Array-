Create and Display Array Elements
Python
Copy code
# Simple Array program using List (Python 2.7)

arr = [10, 20, 30, 40, 50]

print "Array elements are:"
for i in arr:
    print i
✔ Output:
Copy code

Array elements are:
10
20
30
40
50
2️⃣ Insert Elements into an Array
Python
Copy code
arr = []

n = int(raw_input("Enter number of elements: "))

for i in range(n):
    value = int(raw_input("Enter element: "))
    arr.append(value)

print "Array elements are:"
print arr
3️⃣ Search an Element in Array
Python
Copy code
arr = [5, 10, 15, 20, 25]

key = int(raw_input("Enter element to search: "))

if key in arr:
    print "Element found"
else:
    print "Element not found"
4️⃣ Find Sum of Array Elements
Python
Copy code
arr = [2, 4, 6, 8]
total = 0

for i in arr:
    total = total + i

print "Sum of array elements:", total
