# Frontend
Testing with Next.JS:
https://nextjs.org/docs/testing

Framework TBA

# Backend
Backend unit/integration test are done with the unittest framework.
Because we work with docker, the tests needs to run in the docker. This can be done with following commands.
1. Run all tests:
    `docker exec -it DrTrottoir-be python manage.py test`

2. Run one test file:
    `docker exec -it DrTrottoir-be python manage.py test drtrottoir.tests.<TESTFILE>`

3. Run one test class:
    `docker exec -it DrTrottoir-be python manage.py test drtrottoir.tests.<TESTFILE>:<TESTCLASS>`

4. Run a single test:
    `docker exec -it DrTrottoir-be python manage.py test drtrottoir.tests.<TESTFILE>:<TESTCLASS>.<TESTMETHOD>`


Documentation about unittest:
* [django docs](https://docs.djangoproject.com/en/4.1/topics/testing/)
* [mdn docs](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Django/Testing)

Some other useful tools:
* Coverage testing met coverage.py, [Link](https://coverage.readthedocs.io/en/latest/)
* Selenium, automate testing in a real browser.