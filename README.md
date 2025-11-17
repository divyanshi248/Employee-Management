# Employee-Management
This C program is a console-based Employee Management System that allows a user to manage employee records. It stores employee details using a structure and provides basic operations such as adding, viewing, searching, and deleting records.
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

struct Employee {
    int id;
    char name[50];
    int age;
    char designation[50];
    float salary;
};

void addEmployee(struct Employee employees[], int *count) {
    printf("Enter Employee ID: ");
    scanf("%d", &employees[*count].id);

    printf("Enter Name: ");
    scanf(" %[^\n]s", employees[*count].name);

    printf("Enter Age: ");
    scanf("%d", &employees[*count].age);

    printf("Enter Designation: ");
    scanf(" %[^\n]s", employees[*count].designation);

    printf("Enter Salary: ");
    scanf("%f", &employees[*count].salary);

    (*count)++;
    printf("Employee added successfully!");
}

void displayEmployees(struct Employee employees[], int count) {
    if (count == 0) {
        printf("No employee records available.\n");
        return;
    }

    printf("\nEmployee Records:\n");
    for (int i = 0; i < count; i++) {
        printf("\nID: %d", employees[i].id);
        printf("\nName: %s", employees[i].name);
        printf("\nAge: %d", employees[i].age);
        printf("\nDesignation: %s", employees[i].designation);
        printf("\nSalary: %.2f\n", employees[i].salary);
    }
}

void searchEmployee(struct Employee employees[], int count) {
    int id, found = 0;
    printf("Enter Employee ID to search: ");
    scanf("%d", &id);

    for (int i = 0; i < count; i++) {
        if (employees[i].id == id) {
            printf("\nEmployee Found:\n");
            printf("ID: %d\n", employees[i].id);
            printf("Name: %s\n", employees[i].name);
            printf("Age: %d\n", employees[i].age);
            printf("Designation: %s\n", employees[i].designation);
            printf("Salary: %.2f\n", employees[i].salary);
            found = 1;
            break;
        }
    }

    if (!found) {
        printf("Employee with ID %d not found.\n", id);
    }
}

void deleteEmployee(struct Employee employees[], int *count) {
    int id, found = 0;
    printf("Enter Employee ID to delete: ");
    scanf("%d", &id);

    for (int i = 0; i < *count; i++) {
        if (employees[i].id == id) {
            for (int j = i; j < *count - 1; j++) {
                employees[j] = employees[j + 1];
            }
            (*count)--;
            found = 1;
            printf("Employee deleted successfully.\n");
            break;
        }
    }

    if (!found) {
        printf("Employee with ID %d not found.\n", id);
    }
}

int main() {
    struct Employee employees[100];
    int count = 0;
    int choice;

    while (1) {
        printf("\n--- Employee Management System ---\n");
        printf("1. Add Employee\n");
        printf("2. Display Employees\n");
        printf("3. Search Employee\n");
        printf("4. Delete Employee\n");
        printf("5. Exit\n");
        printf("Enter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                addEmployee(employees, &count);
                break;
            case 2:
                displayEmployees(employees, count);
                break;
            case 3:
                searchEmployee(employees, count);
                break;
            case 4:
                deleteEmployee(employees, &count);
                break;
            case 5:
                exit(0);
            default:
                printf("Invalid choice! Please try again.\n");
        }
    }

    return 0;
}
