# Online Course Assessment

A Django course app with lessons, enrollment, multiple-choice exams, and individual exam results. Course administrators can edit questions, answer choices, and point values in Django admin.

## Run locally with Python 3.12

```sh
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py loaddata mock_exam
python manage.py createsuperuser
python manage.py runserver
```

Load the sample fixture into a fresh database. Open http://127.0.0.1:8000/onlinecourse/ to register, enroll in Django Foundations, and submit the mock exam. Open http://127.0.0.1:8000/admin/ to manage the course.

Each question awards its full point value when the selected choices exactly match its correct choices. The mock exam passes at 80 percent. Results are accessible to the learner who submitted the attempt.
