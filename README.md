![django-logic-celery](https://user-images.githubusercontent.com/6745569/87846587-7e57f580-c903-11ea-8ef7-b3ca129c92b1.png)

> **Retired package**
>
> Do not install this package. It was written for `django-logic` 0.1.x (2020).
> It does not work with `django-logic` 1.0.0 or later.
>
> Since `django-logic` 0.16.0, background transitions need no Celery and no broker.
> Declare a `BackgroundTransition` and run the built-in worker:
> `python manage.py dl_worker --queues django_logic`.
>
> **To move an old project:**
> 1. Remove `django-logic-celery` and the Celery wiring from the project.
> 2. Replace `CeleryTransition` with `BackgroundTransition` from `django_logic.background`.
> 3. Replace `CeleryAction` with a `BackgroundTransition` that has no `target`.
> 4. Follow the [upgrade guide of django-logic](https://github.com/Borderless360/django-logic/blob/master/docs/upgrading.md).

---

[![Build Status](https://travis-ci.org/Borderless360/django-logic-celery.svg?branch=master)](https://travis-ci.org/Borderless360/django-logic-celery)[![Coverage Status](https://coveralls.io/repos/github/Borderless360/django-logic-celery/badge.svg?branch=master)](https://coveralls.io/github/Borderless360/django-logic-celery?branch=master)

The main idea of [Django Logic](https://github.com/Borderless360/django-logic) is to allow developers implementing
business logic via pure functions. Django-Logic-Celery takes care of the connection
between the pure functions and the business requirements, based on a state of the model object.
Please, make sure to make yourself familiar with [Django Logic](https://github.com/Borderless360/django-logic) first,
as it implements the core functionality and the very package is the only extension allowing using Celery tasks.


## Installation

Do not install this package. Install [django-logic](https://github.com/Borderless360/django-logic#install).

## Contributing

This package is retired. Contribute to [django-logic](https://github.com/Borderless360/django-logic).

## License
[MIT](https://choosealicense.com/licenses/mit/)

## Project status
**Retired.** `django-logic` 0.16.0 and later run background transitions without Celery.
