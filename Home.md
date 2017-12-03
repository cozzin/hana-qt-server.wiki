Welcome to the hana-qt-server wiki!
서버 실행
```
python manage.py runserver
```
REST 다시 설치해야하는 경우
https://junebuug.github.io/django-rest-framework01/ 참고
```
pip3 install django-rest-swagger==0.3.10
pip3 install djangorestframework
pip3 install django
```

프로젝트명/Settings.py
```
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
```
from django.conf.urls import url,include
from django.contrib import admin

urlpatterns = [
    url(r'^admin/', admin.site.urls),
    url(r'^rest-api/', include('rest_framework.urls')),
    url(r'^rest-swagger/', include('rest_framework_swagger.urls')),
]
```