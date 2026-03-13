
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None

class LinkedList:
    def __init__(self):
        self.head = None

    def insert(self, data):
        newnode = Node(data)
        if self.head == None:
            self.head = newnode
        else:
            temp = self.head
            while temp.next:
                temp = temp.next
            temp.next = newnode

    def delete(self, key):
        temp = self.head

        if temp is not None:
            if temp.data == key:
                self.head = temp.next
                temp = None
                return

        prev = None
        while temp is not None:
            if temp.data == key:
                break
            prev = temp
            temp = temp.next

        if temp == None:
            print "Element not found"
            return

        prev.next = temp.next
        temp = None

    def display(self):
        temp = self.head
        while temp:
            print temp.data
            temp = temp.next

l = LinkedList()

n = int(raw_input("Enter number of elements: "))
for i in range(n):
    x = int(raw_input("Enter element: "))
    l.insert(x)

key = int(raw_input("Enter element to delete: "))
l.delete(key)

print "Linked List after deletion:"
l.display()


OUTPUT 

Enter number of elements: 4
Enter element: 10
Enter element: 20
Enter element: 30
Enter element: 40
Enter element to delete: 20

Linked List after deletion:
10
30
40
