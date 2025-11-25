#============= Library Book Borrowing System ================
admin_username = "admin"
admin_password = "admin123"

students = {}
borrowed_books = []
#==========admin function===========
def admin_login():
    print("Admin Login")
    username = input("Enter username: ")
    password = input("Enter password: ")

    if username == admin_username and password == admin_password:
        print("Admin Login Successful.")
        admin_menu()
    else:
        print("Invalid admin credentials.")

def admin_menu():
    while True:
        print("\nAdmin Menu:")
        print("1. Log a borrowed book")
        print("2. View borrowed books")
        print("3. Delete a borrowed book")
        print("4. View student accounts")
        print("5. Logout")

        choice = input("Enter choice: ")

        if choice == "1":
            book = input("Enter the name of the borrowed book: ")
            borrowed_books.append(book)
            print(f"Book '{book}' logged successfully.")

        elif choice == "2":
            if not borrowed_books:
                print("No borrowed books yet.")
            else:
                print("Borrowed Books:")
                for book in borrowed_books:
                    print(f"- {book}")

        elif choice == "3":
            if not borrowed_books:
                print("No borrowed books to delete.")
            else:
                book_to_delete = input("Enter the name of the book to delete: ")
                if book_to_delete in borrowed_books:
                    borrowed_books.remove(book_to_delete)
                    print(f"Book '{book_to_delete}' deleted successfully.")
                else:
                    print(f"Book '{book_to_delete}' not found.")

        elif choice == "4":
            if not students:
                print("No student accounts yet.")
            else:
                print("Student Accounts (username: password):")
                for user, pwd in students.items():
                    print(f"- {user},{pwd}")

        elif choice == "5":
            print("Logging out...")
            break

        else:
            print("Invalid choice. Please try again.")

# ==========Student Functions===========
def create_student_account(username):
    if username in students:
        print("Username already exists! Try logging in.")
        return
    password = input("Create a password for your student account: ")
    students[username] = password
    print(f"Student account '{username}' created successfully!")

def student_login():
    print("Student Login")
    username = input("Enter username: ")

    if username in students:
        password = input("Enter password: ")
        if students[username] == password:
            print("Student login successful!")
            student_menu(username)
        else:
            print("Invalid password.")
    else:
        print("Student account does not exist. Would you like to create a new account? (yes/no)")
        if input().lower() == "yes":
            create_student_account(username)

def student_menu(username):
    while True:
        print(f"\nStudent Menu ({username}):")
        print("1. Log a borrowed book")
        print("2. View borrowed books")
        print("3. Logout")

        choice = input("Enter choice: ")

        if choice == "1":
            book = input("Enter the name of the borrowed book: ")
            borrowed_books.append(book)
            print(f"Book '{book}' logged successfully.")

        elif choice == "2":
            if not borrowed_books:
                print("No borrowed books yet.")
            else:
                print("Borrowed Books:")
                for book in borrowed_books:
                    print(f"- {book}")



        elif choice == "3":
            print("Logging out...")
            break

        else:
            print("Invalid choice. Please try again.")
def main():
    while True:
        print("\nWelcome to the Library System!")
        print("1. Admin Login")
        print("2. Student Login")
        print("3. Exit")
        choice = input("Enter choice: ")

        if choice == "1":
            admin_login()
        elif choice == "2":
            student_login()
        elif choice == "3":
            print("Goodbye!")
            break
        else:
            print("Invalid choice")

main()











#By Group 2 ðŸ™‚
