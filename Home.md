서버 실행
```
python manage.py runserver
```
모델 갱신
```
python manage.py makemigrations blog
python manage.py migrate blog
```

----
REST 다시 설치해야하는 경우, 아래 글 참고
* https://devissue.wordpress.com/2015/02/03/pycharm%EA%B3%BC-%ED%95%A8%EA%BB%98-django%EC%99%80-restframework%EB%A5%BC-%ED%99%9C%EC%9A%A9%ED%95%98%EC%97%AC-rest-api-%EB%A7%8C%EB%93%A4%EA%B8%B0/
* https://junebuug.github.io/django-rest-framework01/
```
pip3 install django-rest-swagger==0.3.10
pip3 install djangorestframework
pip3 install django
```

프로젝트명/Settings.py
```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',

    # REST framework
    'rest_framework',

    # REST framework Swagger
    'rest_framework_swagger',
]
```
프로젝트명 / urls.py
```python
from django.conf.urls import url,include
from django.contrib import admin

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^rest-api/', include('rest_framework.urls')),
    url(r'^rest-swagger/', include('rest_framework_swagger.urls')),
]
```