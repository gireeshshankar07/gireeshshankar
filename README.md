import tkinter as tk
from tkinter import messagebox

# Set your password here
CORRECT_PASSWORD = "1234"


def check_password():
    entered = password_entry.get()
    if entered == CORRECT_PASSWORD:
        lock_window.destroy()
        open_main_app()
    else:
        messagebox.showerror("Error", "Incorrect Password")


def open_main_app():
    main_app = tk.Tk()
    main_app.title("Unlocked App")
    main_app.geometry("300x200")

    label = tk.Label(main_app, text="Welcome! Your app is unlocked 🎉", font=("Arial", 12))
    label.pack(pady=50)

    main_app.mainloop()


# Lock window
lock_window = tk.Tk()
lock_window.title("App Lock")
lock_window.geometry("300x200")

label = tk.Label(lock_window, text="Enter Password", font=("Arial", 12))
label.pack(pady=20)

password_entry = tk.Entry(lock_window, show="*", width=25)
password_entry.pack()

btn = tk.Button(lock_window, text="Unlock", command=check_password)
btn.pack(pady=10)

lock_window.mainloop()
