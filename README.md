class Student:
    def __init__(self, name, surname, gender):
        self.name = name
        self.surname = surname
        self.gender = gender
        self.finished_courses = []
        self.courses_in_progress = []
        self.grades = {}
        
class Mentor:
    def __init__(self, name, surname):
        self.name = name
        self.surname = surname
        self.courses_attached = []
        
    def rate_hw(self, student, course, grade):
        if isinstance(student, Student) and course in self.courses_attached and course in student.courses_in_progress:
            if course in student.grades:
                student.grades[course] += [grade]
            else:
                student.grades[course] = [grade]
        else:
            return 'Ошибка'
 
best_student = Student('Ruoy', 'Eman', 'your_gender')
best_student.courses_in_progress += ['Python']
 
cool_mentor = Mentor('Some', 'Buddy')
cool_mentor.courses_attached += ['Python']
 
cool_mentor.rate_hw(best_student, 'Python', 10)
cool_mentor.rate_hw(best_student, 'Python', 10)
cool_mentor.rate_hw(best_student, 'Python', 10)
 
print(best_student.grades)


class Lecturer(Mentor):
    def __init__(self, name, surname): 
        super().__init__(name, surname)
        self.grades = {}
    rate_hw = property(None)

class Reviewer(Mentor):
    def __init__(self, name, surname):
        super().__init__(name, surname)
    def rate_hw(self, student, course, grade):
        if isinstance(student, Student) and course in self.courses_attached and course in student.courses_in_progress:
            if course in student.grades:
                student.grades[course] += [grade]
            else:
                student.grades[course] = [grade]
        else:
            return 'Ошибка'

lecturer = Lecturer('Иван', 'Иванов')
reviewer = Reviewer('Пётр', 'Петров')
print(isinstance(lecturer, Mentor)) # True
print(isinstance(reviewer, Mentor)) # True
print(lecturer.courses_attached)    # []
print(reviewer.courses_attached)    # []


lecturer = Lecturer('Иван', 'Иванов')
reviewer = Reviewer('Пётр', 'Петров')
student = Student('Алёхина', 'Ольга', 'Ж')
 
student.courses_in_progress += ['Python', 'Java']
lecturer.courses_attached += ['Python', 'C++']
reviewer.courses_attached += ['Python', 'C++']
 
print(student.rate_lecture(lecturer, 'Python', 7))   # None
print(student.rate_lecture(lecturer, 'Java', 8))     # Ошибка
print(student.rate_lecture(lecturer, 'С++', 8))      # Ошибка
print(student.rate_lecture(reviewer, 'Python', 6))   # Ошибка
 
print(lecturer.grades)  # {'Python': [7]}

class Mentor:
    def __init__(self, name, surname):
        self.name = name
        self.surname = surname
        self.courses_attached = []


class Lecturer(Mentor):
    def __init__(self, name, surname):
        super().__init__(name, surname)
        self.grades = {}  # Словарь для оценок от студентов вида {'Курс': [оценки]}

    def _get_avg_grade(self):
        """Вспомогательный метод для расчета средней оценки за лекции"""
        all_grades = []
        for grades_list in self.grades.values():
            all_grades.extend(grades_list)
        if not all_grades:
            return 0.0
        return sum(all_grades) / len(all_grades)

    def __str__(self):
        return (f"Имя: {self.name}\n"
                f"Фамилия: {self.surname}\n"
                f"Средняя оценка за лекции: {self._get_avg_grade():.1f}")

    # Магические методы сравнения лекторов по средней оценке
    def __eq__(self, other):
        if type(self) is not type(other):
            return NotImplemented
        return self._get_avg_grade() == other._get_avg_grade()

    def __lt__(self, other):
        if type(self) is not type(other):
            return NotImplemented
        return self._get_avg_grade() < other._get_avg_grade()

    def __gt__(self, other):
        if type(self) is not type(other):
            return NotImplemented
        return self._get_avg_grade() > other._get_avg_grade()


class Reviewer(Mentor):
    def rate_hw(self, student, course, grade):
        """Выставление оценок студентам за домашние задания"""
        if isinstance(student, Student) and course in self.courses_attached and course in student.courses_in_progress:
            if course in student.grades:
                student.grades[course] += [grade]
            else:
                student.grades[course] = [grade]
        else:
            return 'Ошибка'

    def __str__(self):
        return f"Имя: {self.name}\nФамилия: {self.surname}"


class Student:
    def __init__(self, name, surname, gender):
        self.name = name
        self.surname = surname
        self.gender = gender
        self.finished_courses = []
        self.courses_in_progress = []
        self.grades = {}  # Словарь для оценок за ДЗ вида {'Курс': [оценки]}

    def rate_lecture(self, lecturer, course, grade):
        """Выставление оценок лекторам за лекции"""
        if (isinstance(lecturer, Lecturer) and 
                course in self.courses_in_progress and 
                course in lecturer.courses_attached):
            if course in lecturer.grades:
                lecturer.grades[course] += [grade]
            else:
                lecturer.grades[course] = [grade]
        else:
            return 'Ошибка'

    def _get_avg_grade(self):
        """Вспомогательный метод для расчета средней оценки за домашние задания"""
        all_grades = []
        for grades_list in self.grades.values():
            all_grades.extend(grades_list)
        if not all_grades:
            return 0.0
        return sum(all_grades) / len(all_grades)

    def __str__(self):
        courses_progress = ", ".join(self.courses_in_progress)
        courses_finished = ", ".join(self.finished_courses)
        return (f"Имя: {self.name}\n"
                f"Фамилия: {self.surname}\n"
                f"Средняя оценка за домашние задания: {self._get_avg_grade():.1f}\n"
                f"Курсы в процессе изучения: {courses_progress}\n"
                f"Завершенные курсы: {courses_finished}")

    # Магические методы сравнения студентов по средней оценке за ДЗ
    def __eq__(self, other):
        if type(self) is not type(other):
            return NotImplemented
        return self._get_avg_grade() == other._get_avg_grade()

    def __lt__(self, other):
        if type(self) is not type(other):
            return NotImplemented
        return self._get_avg_grade() < other._get_avg_grade()

    def __gt__(self, other):
        if type(self) is not type(other):
            return NotImplemented
        return self._get_avg_grade() > other._get_avg_grade()


def avg_students_grade_by_course(students_list, course_name):
    """Считает среднюю оценку за ДЗ по всем студентам в рамках конкретного курса"""
    all_grades = []
    for student in students_list:
        if course_name in student.grades:
            all_grades.extend(student.grades[course_name])
    if not all_grades:
        return 0.0
    return sum(all_grades) / len(all_grades)


def avg_lecturers_grade_by_course(lecturers_list, course_name):
    """Считает среднюю оценку за лекции по всем лекторам в рамках конкретного курса"""
    all_grades = []
    for lecturer in lecturers_list:
        if course_name in lecturer.grades:
            all_grades.extend(lecturer.grades[course_name])
    if not all_grades:
        return 0.0
    return sum(all_grades) / len(all_grades)


student_1 = Student('Ruoy', 'Eman', 'Male')
student_2 = Student('Mary', 'Jane', 'Female')

lecturer_1 = Lecturer('Some', 'Buddy')
lecturer_2 = Lecturer('John', 'Doe')

reviewer_1 = Reviewer('Anakin', 'Skywalker')
reviewer_2 = Reviewer('Obi-Wan', 'Kenobi')

# Настраиваем курсы
student_1.courses_in_progress += ['Python', 'Git']
student_1.finished_courses += ['Введение в программирование']

student_2.courses_in_progress += ['Python']

lecturer_1.courses_attached += ['Python', 'Git']
lecturer_2.courses_attached += ['Python']

reviewer_1.courses_attached += ['Python', 'Git']
reviewer_2.courses_attached += ['Python']

reviewer_1.rate_hw(student_1, 'Python', 10)
reviewer_1.rate_hw(student_1, 'Python', 9)
reviewer_1.rate_hw(student_1, 'Git', 8)

reviewer_2.rate_hw(student_2, 'Python', 8)
reviewer_2.rate_hw(student_2, 'Python', 7)


student_1.rate_lecture(lecturer_1, 'Python', 10)
student_1.rate_lecture(lecturer_1, 'Git', 10)

student_2.rate_lecture(lecturer_2, 'Python', 9)
student_2.rate_lecture(lecturer_2, 'Python', 8)


print("--- Проверка метода __str__ ---")
print(reviewer_1)
print("-" * 30)
print(lecturer_1)
print("-" * 30)
print(student_1)
print("=" * 30)

print("\n--- Проверка сравнения ---")
print(f"Студент 1 > Студент 2: {student_1 > student_2}")   # True, так как 9.0 > 7.5
print(f"Лектор 1 == Лектор 2: {lecturer_1 == lecturer_2}") # False, так как 10.0 != 8.5
print("=" * 30)

print("\n--- Проверка глобальных функций ---")
students = [student_1, student_2]
lecturers = [lecturer_1, lecturer_2]

avg_st_python = avg_students_grade_by_course(students, 'Python')
print(f"Средняя оценка студентов по курсу 'Python': {avg_st_python:.1f}")

avg_lec_python = avg_lecturers_grade_by_course(lecturers, 'Python')
print(f"Средняя оценка лекторов по курсу 'Python': {avg_lec_python:.1f}")
