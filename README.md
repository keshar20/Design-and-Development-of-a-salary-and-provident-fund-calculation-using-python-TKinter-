
import mysql.connector
from tkinter import *
from tkinter import messagebox
import sqlite3
import pandas

db = sqlite3.connect("keshar_project.db")
c = db.cursor()

c.execute("""
CREATE TABLE IF NOT EXISTS salary_data20(
    Name TEXT,
    Salary REAL,
    Annual_Salary REAL,
    PF REAL,
    Net_Salary REAL
)
""")

db.commit()
db.close()

root = Tk()                                        
root.geometry('600x500')
root.title("Salary Calculator")
root.config(bg='blue')

# ---------------- GET SALARY ---------------- #
def calculate_values():
    try:
        Name = text1.get()
        Salary = float(enter2.get())

        if Salary < 0:
            messagebox.showerror("Error", "Salary cannot be negative")
            return None

        Annual_Salary = Salary * 12
        PF = Salary * 0.12
        Net_Salary = Salary - PF

        Annual_Salary_label.config(text=f"Annual Salary : {Annual_Salary:.2f}")
        PF_label.config(text=f"PF : {PF:.2f}")
        Net_Salary_label.config(text=f"Net Salary : {Net_Salary:.2f}")

        return Name, Salary, Annual_Salary, PF, Net_Salary

    except ValueError:
        messagebox.showerror("Error", "Enter valid salary")
        return None
    try:
        Name = enter1.get()
        salary_data = calculate_values()
        if salary_data is None:
            return
        Name, Salary, Annual_Salary, PF, Net_Salary = salary_data
        db = sqlite3.connect("keshar_project.db")
        c = db.cursor()
        c.execute(
            "INSERT INTO salary_data20 VALUES (?,?,?,?,?)",
        (Name, Salary, Annual_Salary, PF, Net_Salary))
        db.commit()
        db.close()
        messagebox.showinfo("Success", "Data Saved Successfully")

    except Exception as e:
        messagebox.showerror("Error", str(e))


# ---------------- SAVE DATA ---------------- #
def add_data1():
    try:
        data1 = text1.get()
        data2 = enter2.get()

        if data1 == "" or data2 == "":
            messagebox.showwarning("Input Error", "All fields are required")
            return

        salary_data = calculate_values()

        if salary_data is None:
            return

        Name, Salary, Annual_Salary, PF, Net_Salary = salary_data

        db = sqlite3.connect("keshar_project.db")
        c = db.cursor()

        c.execute("""
            INSERT INTO salary_data20
            (Name, Salary, Annual_Salary, PF, Net_Salary)
            VALUES (?, ?, ?, ?, ?)
        """, (Name, Salary, Annual_Salary, PF, Net_Salary))

        db.commit()
        db.close()

        messagebox.showinfo("Success", "Data Saved Successfully")

    except Exception as e:
        messagebox.showerror("Error", str(e))
# ---------------- UI ---------------- #
lbl1 = Label(root, text='Name', font=('arial', 12, 'bold'),background='blue', foreground='white')
lbl1.place(x=20, y=40)

text1 = Entry(root, width=50)
text1.place(x=20, y=70)

lbl2 = Label(root, text='Salary', font=('arial', 14,'bold'),background='blue', foreground='white')
lbl2.place(x=200, y=30)

enter2 = Entry(root, width=25)
enter2.place(x=200, y=70)


btn1 = Button(
    root,
    text='Calculation',
    bg='green',
    fg='white',
    command=calculate_values,
    width=15
)


btn1.place(x=230, y=130)
# SAVE BUTTON
save_btn = Button(
    root,
    text='Save Data',
    bg='red',
    fg='white',
    command=add_data1,
    width=15
)
save_btn.place(x=230, y=170)

# RESULT LABELS
Annual_Salary_label = Label(root, text="Annual_Salary", font=('arial', 14, 'bold'),background='blue', foreground='white')
Annual_Salary_label.place(x=150, y=240)

PF_label = Label(root, text="PF", font=('arial', 14, 'bold'),background='blue', foreground='white')
PF_label.place(x=150, y=290)

Net_Salary_label = Label(root, text="Net_Salary", font=('arial', 14, 'bold'),background='blue', foreground='white')
Net_Salary_label.place(x=150, y=340)

root.mainloop()
