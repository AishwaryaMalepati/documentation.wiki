Welcome to the documentation wiki!

Implementing JSON web token authentication:

username: webadm
password: g0rd0n24

https://richardtier.com/2014/02/25/django-rest-framework-user-endpoint/

Backend:
1) Install djangorestframework-jwt 
source scheduler/sdlrenv/bin/activate
$ pip install djangorestframework-jwt 
2) 
In your settings.py, add JSONWebTokenAuthentication to Django REST framework's DEFAULT_AUTHENTICATION_CLASSES.
REST_FRAMEWORK = {
    'DEFAULT_PERMISSION_CLASSES': (
        'rest_framework.permissions.IsAuthenticated',
    ),
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_jwt.authentication.JSONWebTokenAuthentication',
        'rest_framework.authentication.SessionAuthentication',
        'rest_framework.authentication.BasicAuthentication',
    ),
}
3)
In your urls.py add the following URL route to enable obtaining a token via a POST included the user's username and password.
from rest_framework_jwt.views import obtain_jwt_token
#...

urlpatterns = [
    '',
    # ...

    url(r'^api-token-auth/', obtain_jwt_token),
]
Frontend: http://jasonwatmore.com/post/2016/08/16/angular-2-jwt-authentication-example-tutorial
1) 
npm install angular2-jwt
2) Follow tutorial.. chnage autherntication service:
/**
 * Created by ash on 5/22/17.
 */
import { Injectable } from '@angular/core';
import {Http, Headers, Response, RequestOptions} from '@angular/http';
import { Observable } from 'rxjs';
import 'rxjs/add/operator/map';


@Injectable()
export class AuthenticationService {
  public token: string;

  constructor(private http: Http) {
    // set token if saved in local storage
 var currentUser = JSON.parse(localStorage.getItem('currentUser'));
    this.token = currentUser && currentUser.token;
  }
  login(username: string, password: string): Observable<boolean> {
    let headers = new Headers({
      'Accept': 'application/json',
      'Content-Type': 'application/json',
      'headerPrefix' : 'JWT'
 });
    let options = new RequestOptions({
      headers: headers
 });
    return this.http.post('http://138.197.101.197/api-token-auth/', JSON.stringify({ username: username, password: password }), options)
      .map((response: Response) => {
        // login successful if there's a jwt token in the response
 let token = response.json() && response.json().token;
        if (token) {
          // set token property
 this.token = token;

          // store username and jwt token in local storage to keep user logged in between page refreshes
 localStorage.setItem('currentUser', JSON.stringify({ username: username, token: token }));

          // return true to indicate successful login
 return true;
        } else {
          // return false to indicate failed login
 return false;
        }
      });
  }

  logout(): void {
    // clear token remove user from local storage to log user out
 this.token = null;
    localStorage.removeItem('currentUser');
  }
}

