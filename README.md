#include <stdio.h>
#include <string.h>

struct Student {
    int id;
    char name[50];
    float marks;
};

struct Student s[100];
int count = 0;

// Add Student
void addStudent() {
    printf("\nEnter ID: ");
    scanf("%d", &s[count].id);

    printf("Enter Name: ");
    scanf(" %[^\n]", s[count].name);

    printf("Enter Marks: ");
    scanf("%f", &s[count].marks);

    count++;
    printf("\nStudent Added Successfully!\n");
}

// Display Students
void displayStudents() {
    if (count == 0) {
        printf("\nNo records found!\n");
        return;
    }

    printf("\n--- Student Records ---\n");
    for (int i = 0; i < count; i++) {
        printf("ID: %d | Name: %s | Marks: %.2f\n",
               s[i].id, s[i].name, s[i].marks);
    }
}

// Search Student
void searchStudent() {
    int id, found = 0;

    printf("\nEnter ID to search: ");
    scanf("%d", &id);

    for (int i = 0; i < count; i++) {
        if (s[i].id == id) {
            printf("\nFound: ID: %d | Name: %s | Marks: %.2f\n",
                   s[i].id, s[i].name, s[i].marks);
            found = 1;
            break;
        }
    }

    if (!found)
        printf("\nStudent not found!\n");
}

// Delete Student
void deleteStudent() {
    int id, found = 0;

    printf("\nEnter ID to delete: ");
    scanf("%d", &id);

    for (int i = 0; i < count; i++) {
        if (s[i].id == id) {
            for (int j = i; j < count - 1; j++) {
                s[j] = s[j + 1];
            }
            count--;
            found = 1;
            break;
        }
    }

    if (found)
        printf("\nStudent Deleted Successfully!\n");
    else
        printf("\nStudent not found!\n");
}

// Main Menu
int main() {
    int choice;

    while (1) {
        printf("\n===== Student Management System =====\n");
        printf("1. Add Student\n");
        printf("2. Display Students\n");
        printf("3. Search Student\n");
        printf("4. Delete Student\n");
        printf("5. Exit\n");

        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1: addStudent(); break;
            case 2: displayStudents(); break;
            case 3: searchStudent(); break;
            case 4: deleteStudent(); break;
            case 5: return 0;
            default: printf("\nInvalid choice!\n");
        }
    }
}
