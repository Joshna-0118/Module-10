# Module-10

# Name: Joshna.M
# Reference Number: 212225230118

# EXP NO: 16 – C Program to Search a Given Element in the Given Linked List
# Aim
To write a C program to search a given element in the given linked list.

# Algorithm
1. Define a structure for a linked list node.
2. Create a linked list with character elements.
3. Define a search function to find the given character.
4. Traverse the linked list using a temporary pointer.
5. If the element is found, display its position.
6. Otherwise, display "Element not found".
7. Stop the program.
   
# Program
```
#include <stdio.h>
#include <stdlib.h>
struct node
{
    char data;
    struct node *next;
};
void search(struct node *head, char key)
{
    int pos = 1, found = 0;
    while (head != NULL)
    {
        if (head->data == key)
        {
            printf("Element found at position %d", pos);
            found = 1;
            break;
        }
        head = head->next;
        pos++;
    }
    if (!found)
        printf("Element not found");
}
int main()
{
    struct node *head, *second, *third;
    head = malloc(sizeof(struct node));
    second = malloc(sizeof(struct node));
    third = malloc(sizeof(struct node));
    head->data = 'A';
    head->next = second;
    second->data = 'B';
    second->next = third;
    third->data = 'C';
    third->next = NULL;
    search(head, 'B');
    return 0;
}
```
# Output

<img width="821" height="242" alt="image" src="https://github.com/user-attachments/assets/710df526-e1a0-44c0-a30f-f15c80c826fa" />

# Result
Thus, the program to search a given element in the given linked list is verified successfully.

# EXP NO: 17 – C Program to Insert a Node in a Linked List
# Aim
To write a C program to insert a node in a linked list.

# Algorithm
1. Define a structure for a linked list node.
2. Create an insert function to insert a new node.
3. Allocate memory for the new node.
4. Store the character data in the new node.
5. If the list is empty, make the new node as head.
6. Otherwise, traverse to the last node.
7. Insert the new node at the end.
8. Display the linked list.
   
# Program
```
#include <stdio.h>
#include <stdlib.h>
struct node
{
    char data;
    struct node *next;
};
struct node *head = NULL;
void insert(char value)
{
    struct node *newnode, *temp;
    newnode = malloc(sizeof(struct node));
    newnode->data = value;
    newnode->next = NULL;
    if (head == NULL)
        head = newnode;
    else
    {
        temp = head;
        while (temp->next != NULL)
            temp = temp->next;
        temp->next = newnode;
    }
}
void display()
{
    struct node *temp = head;
    printf("Linked List: ");
    while (temp != NULL)
    {
        printf("%c -> ", temp->data);
        temp = temp->next;
    }
    printf("NULL");
}
int main()
{
    insert('A');
    insert('B');
    insert('C');
    display();
    return 0;
}
```
# Output

<img width="788" height="214" alt="image" src="https://github.com/user-attachments/assets/ab7eb285-6876-4d02-844a-9bcb0bd14703" />

# Result
Thus, the program to insert a node in a linked list is verified successfully.

# EXP NO: 18 – C Program to Traverse a Doubly Linked List
# Aim
To write a C program to traverse a doubly linked list.

# Algorithm
1. Define a structure for a doubly linked list node.
2. Create nodes and connect them using prev and next pointers.
3. Initialize a temporary pointer to the head.
4. Traverse the list using a while loop.
5. Display the data of each node.
6. Move to the next node until NULL is reached.
7. Stop the program.
   
# Program
```
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    struct node *prev;
    struct node *next;
};
int main()
{
    struct node *head, *second, *third, *temp;
    head = malloc(sizeof(struct node));
    second = malloc(sizeof(struct node));
    third = malloc(sizeof(struct node));
    head->data = 10;
    head->prev = NULL;
    head->next = second;
    second->data = 20;
    second->prev = head;
    second->next = third;
    third->data = 30;
    third->prev = second;
    third->next = NULL;
    temp = head;
    printf("Doubly Linked List: ");
    while (temp != NULL)
    {
        printf("%d <-> ", temp->data);
        temp = temp->next;
    }
    printf("NULL");
    return 0;
}
```
# Output

<img width="824" height="277" alt="image" src="https://github.com/user-attachments/assets/1ccb2437-7645-455c-8965-51c20e2b3393" />

# Result
Thus, the program to traverse a doubly linked list is verified successfully.

# EXP NO: 19 – C Program to Insert an Element in Doubly Linked List
# Aim
To write a C program to insert an element in a doubly linked list.

# Algorithm

1. Define a structure for a doubly linked list node.
2. Create a new node and allocate memory.
3. Store the given value in the new node.
4. If the list is empty, make the new node as head.
5. Otherwise, traverse to the last node.
6. Set the new node's prev pointer to the last node.
7. Set the last node's next pointer to the new node.
8. Display the doubly linked list.
   
# Program
```
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    struct node *prev;
    struct node *next;
};
struct node *head = NULL;
void insert(int value)
{
    struct node *newnode, *temp;
    newnode = malloc(sizeof(struct node));
    newnode->data = value;
    newnode->prev = NULL;
    newnode->next = NULL;
    if (head == NULL)
        head = newnode;
    else
    {
        temp = head;
        while (temp->next != NULL)
            temp = temp->next;
        temp->next = newnode;
        newnode->prev = temp;
    }
}
void display()
{
    struct node *temp = head;
    printf("Doubly Linked List: ");
    while (temp != NULL)
    {
        printf("%d <-> ", temp->data);
        temp = temp->next;
    }
    printf("NULL");
}
int main()
{
    insert(10);
    insert(20);
    insert(30);
    insert(40);
    display();
    return 0;
}
```
# Output

<img width="819" height="241" alt="image" src="https://github.com/user-attachments/assets/b3c3e6c0-49a4-4218-8f98-cbea92f6b39d" />

# Result
Thus, the program to insert an element in a doubly linked list is verified successfully.

# EXP NO: 20 – C Function to Delete a Given Element in the Given Linked List
# Aim
To write a C function that deletes a given element from a linked list.

# Algorithm
1. Define a structure for a linked list node.
2. Check whether the linked list is empty.
3. If empty, display "List is Empty".
4. Traverse the linked list to find the given element.
5. If the element is found in the first node, update the head pointer.
6. Otherwise, update the previous node's next pointer.
7. Free the memory of the deleted node.
8. If the element is not found, display "Element not found".
9. Display the remaining linked list.
    
# Program
```
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    struct node *next;
};
struct node *head = NULL;
void insert(int value)
{
    struct node *newnode, *temp;
    newnode = malloc(sizeof(struct node));
    newnode->data = value;
    newnode->next = NULL;
    if (head == NULL)
        head = newnode;
    else
    {
        temp = head;

        while (temp->next != NULL)
            temp = temp->next;

        temp->next = newnode;
    }
}
void delete(int key)
{
    struct node *temp = head, *prev = NULL;
    if (head == NULL)
    {
        printf("List is Empty");
        return;
    }
    if (head->data == key)
    {
        head = head->next;
        free(temp);
        return;
    }
    while (temp != NULL && temp->data != key)
    {
        prev = temp;
        temp = temp->next;
    }
    if (temp == NULL)
    {
        printf("Element not found");
        return;
    }
    prev->next = temp->next;
    free(temp);
}
void display()
{
    struct node *temp = head;
    printf("Linked List: ");
    while (temp != NULL)
    {
        printf("%d -> ", temp->data);
        temp = temp->next;
    }
    printf("NULL");
}
int main()
{
    insert(10);
    insert(20);
    insert(30);
    insert(40);
    printf("Before Deletion:\n");
    display();
    delete(20);
    printf("\nAfter Deletion:\n");
    display();
    return 0;
}
```
# Output

<img width="825" height="299" alt="image" src="https://github.com/user-attachments/assets/0833e001-3c12-454f-9acf-99e9572e6f26" />

# Result
Thus, the function that deletes a given element from a linked list is verified successfully.
