React Component Hierarchy with Wireframes

# **General**
##  App 
  * `NavBar`
  * `MainPage` (all other Components are rendered inside here)
  * `Footer`

## **Users**

##  Nav Bar 
  * Components
     * `SessionFormContainer` 
     * `SessionForm` 
     *  State: `session`
     *  Route: `/#/login`

![landing page](https://github.com/Meenakshi-Anand/Mail-notes/blob/master/wireframes/ladingpage.png)

##  Main Page 
  * Components
    * `UserFormContainer` 
    * `UserForm`
    * State: `users`
    * Route: `/#/login`

![login page](https://github.com/Meenakshi-Anand/Mail-notes/blob/master/wireframes/loginpage.png)


## Logout 
  * Components
     * `SessionFormContainer` 
     * `SessionForm` 
     *  State: `session`
     *  Route: `/#/logout`



## **Events** 

  * Components
    * `EventsViewContainer`
    * State: `users`
    * Route: `/#/#{user_name}/events`

![Events Page](https://github.com/Meenakshi-Anand/Mail-notes/blob/master/wireframes/Events.png)

## Event Information 

   * Components
    * `EventsINFOContainer`
    * State: `users`
    * Route: `/#/#{user_name}/events/:eventId`

![Events Info Page](https://github.com/Meenakshi-Anand/Mail-notes/blob/master/wireframes/EventsInfo.png)