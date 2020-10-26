 
## What is Stack in Data Structures?
###tack is a linear collection of data.

LIFO(Last In First Out)

Big-O: O(n)

Unlike lists or arrays, random access is not allowed for the objects contained in the stack

Two types of operation in Stack
Push - To add data into the stack
Pop - To remove data from the stack

Stack can be implemented with an Array or Linked List

Why and When do we use Stack?
Stacks allows us to store and retrieve data sequentially.

O(1) : insert and delete operation

undo feature: allowing users to backtrack their actions until the beginning of the session. We can record every action of the user by pushing it to the stack. When the user wants to undo an action, they can pop accordingly from the stack.

How can we implement a stack in Python?
Using the built-in List data structure
Using the deque library
Using the queue. LifoQueue Class

PUSH Operation
Push - adds an element at the top of the stack




POP Operation
Pop - removes an element from the top of the stack




from collections.abc import Iterable
#class ClassName(object):
#>>> when you inherit from "object", this class is a "new style"
#>>> In Python 3.x all classes are new style - no need to set the metaclass.

#class Stack(object):
class Stack:
    def __init__(self, initial_data):
        self.stack = []
        self.initial_data = initial_data
        '''
        isinstance() returns True if the specified object
        is of the specified type, otherwise False
        '''
        if isinstance(initial_data, Iterable):
            self.stack = list(initial_data)

        else:
            raise NotImplementedError('Initial was not iterable data')

    def __repr__(self):
        #直接輸入變數，輸出則為__repr__返回的字串
        return "Stack(initial_data={!r})".format(self.initial_data)

    def __str__(self):
        return "stack({})".format(self.stack)

    #return: int
    def __len__(self):
        return len(self.stack)

    def __getitem__(self, i):
        return self.stack[i]

    @property
    def is_empty(self):
        return len(self.stack) == 0

    #return
    def push(self, data):
        self.stack.append(data)

    #return: data that pop out
    def pop(self):
        if not self.is_empty:
            return self.stack.pop()

    # return: top element in stack
    def peek(self):
        return self.stack[-1]


def main():
    list1 = []
    stack = Stack(list1) 
    print(stack) # stack([])

    stack.push(1)
    print(stack) # stack([1])

    stack.pop()
    print(stack) # stack([])

    stack.push(3)
    print(stack) # stack([3])

    stack.push(4)
    print(stack) # stack([3, 4])

    print(stack.peek()) # 4



if __name__ == '__main__':
    main()
