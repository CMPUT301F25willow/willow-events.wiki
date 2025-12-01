Use this as ref please no time laptop almost dead
[Project CRC cards.txt](https://github.com/user-attachments/files/23867533/Project.CRC.cards.txt)


## ADMIN
### AdminHomeView
| Responsibility | Collaborators |
| :--- | :--- |
|Browse all and delete events| NotificationArrayAdapter|
|Browse all and delete Users| Notification Controller, EventController|
|Browse all and delete event poster images| Admin, Event, SUer|
|Switch page to ProfileView | Notification, ProfileView, Image|

# Old CRC

## USER PROFILES
### RegisterUserView
| Responsibility | Collaborators |
| :--- | :--- |
| Gives user the login ability by displaying fields to enter username and password | UserProfileController |
| Button option for user to be identification via device instead of username and password. |  |
| Gives user the sign up ability by displaying fillable fields in which one can enter information such as name and email | |
| User selects whether or not they want to sign up as an organizer or as a standard user (entrant) | |

### UserProfileDB
| Responsibility | Collaborators |
| :--- | :--- |
| Store user profile details such as username and password | UserProfileController |
| Provide user profile details on request | UserProfile |

### UserProfile
| Responsibility   |  Collaborators |
| :---             | :---           |
| Contains data of the current user such as name, role (admin, organizer or participant) email and geolocation | UserProfileController | 
| Contains notifications destined for the user | ModifyUserProfile |

### UserNotificationView
| Responsibility   |  Collaborators |
| :---             | :---           |
| Displays notifications destined for the user/entrant | NotificationController |
|| Entrant |
|| Notification |

### UserProfileController
| Responsibility | Collaborators |
| :--- | :--- |
| Creates the user profile based on the entries of the registration view | UserProfile |
| Pass registration information such as password and username in the database | RegisterUserView |
| Retrieves the device ID during sign up and on user selection in log-in | UserProfileView |
| Ability to delete user profile |ManageProfilesActivity|
| Stores and manages user profiles in Database |UserProfileDB|

### UserProfileView
| Responsibility   |  Collaborators |
| :---             | :---           |
| Display text to view on speciic fields such as name, email, preferences and location | UserProfileController |
| Display fields to modify on speciic fields such as name, email, preferences and location | UserProfile |
| Button to give user option to delete profile | NotificationController |
| Buttons/checkboxes to subsrcibe or opt-out for notifications from organizers and/or administrator|MainEntrantView|
| Button to return to menu page based on whether user is entrant, organizer or admin|MainOrganizerView|

## USER TYPES

### Entrant
| Responsibility | Collaborators |
| :--- | :--- |
| Defines entrant capabilities to interact with profile | UserProfile |
| Accept/Decline offer from waitlist| WaitlistOffer |
| View event information and opt for notifications| Event |
| Cancel/Register for events | EventRegistration |
| Register/opt-out of waitlist for events | WaitlistRegistrationActivity |
| Query events based on preferences and registration date | EventEntrantView |
| See notifications|UserNotificationView|
| Accept/decline offer |WaitlistOfferView|

### Organizer
| Responsibility   |  Collaborators |
| :---             | :---           |
| Edit, view and delete their own profile | UserProfile |
| Create events | EventCreationView|
| Edit event details|EventModificationView |
| Send notifications to users pertaining to events and waitlists | SendEventNotificationActivity |
| Cancel entrants |EventOrganizerActivity|
| Display and modify waitlist status |WaitlistActivity|
| Run pooling and selection||

### Admin
| Responsibility   |  Collaborators |
| :---             | :---           |
| Manage events |ManageEventsActivity|
| Delete profiles | ManageProfilesActivity  |
| View all notification history |NotificationLogView|
| View and delete posters/images|ManageImagesActivity|

## MAIN MENU

### MainEntrantView
| Responsibility   |  Collaborators |
| :---             | :---           |
| Display scrollable event list with details for each (image, name, date) |Event|
| Display clickable button to view event history |Entrant|
| Display clickable button to view events (not participating)|AllEventList|
| Display clickable button to view all events regardless of participation|EventHistoryList|
| Display clickable button to go to entrant profile details |AvailableEventList|
| Display clickable button to view notifications through scrollable popup|UserProfileView|
| Display clickable button to filter events -> Display categories of events||

### MainOrganizerView
| Responsibility   |  Collaborators |
| :---             | :---           |
|Display clickable button to go to UserProfileView|Organizer|
|Display option to create event via EventCreationView as a popup in this view|UserProfileView|
|Scrollable and clickable list of this.organizer created events to modify|EventCreationView|
||CreatedEventList|
||EventModificationView|
||NotificationListView|

### MainAdministratorView
| Responsibility   |  Collaborators |
| :---             | :---           |
|Displays option to go to notifications, profile, imagelist, event list, user profile list, mainadministratorview| NotificationLogView|
||ManageProfilesActivity|
||ManageEventActivities|
||ManageImageActivity|
||NotificationController|

## EVENTS
### EventCreationView
| Responsibility   |  Collaborators |
| :---             | :---           |
| Displays fields for the organizer to create an event based on the description, poster image and preferences|Organizer|
| Sets registration period |Waitlist | 
| Button to optionally enalble/disable geolocation requirement |Event|
| Button to optionally limit entrant capacity for both waitlist and event| EventController |
| When created, is added to CreatedEventList of this.organizer and AllEventList|CreatedEventList|
||AllEventList|
||MainOrganizerView|

### EventModificationView
| Responsibility   |  Collaborators |
| :---             | :---           |
| Display option for organizer to update the event poster, name, and location|Organizer|
| Display fields for organizer to modify waitlist and event capacity|EventController|
| Display clickable option to go back to MainOrganizerView| MainOrganizerView|
| Display clickable option to go to WaitlistView which contains more options|WaitListView|

### EventEntrantView
| Responsibility   |  Collaborators |
| :---             | :---           |
| Display event poster |Event|
| Display event name, registration period, details, selection process |Entrant|
| Display whether or not event is closed |EventController|
| Display option to join or leave waitlinglist |MainEntrantView|
| Display options for user to register for event if not closed |EventRegistrationActivity|
|Display option to exit back to MainEntrantView|||
| Display options for user to accept or decline invitation to event||

### EventOrganizerActivity
| Responsibility   |  Collaborators |
| :---             | :---           |
| Option to display final list of entrants in the event |Event|
| Option to display list of entrants who joined the waiting list|Entrant|
| Display functionality to export final list entrants through CSV |EventController|
| Display functionality to run custom pooling/selection from entrants in waitlist |WaitlistController|
||Organizer|

### EventRegistrationActivity
| Responsibility   |  Collaborators |
| :---             | :---           |
| Display option for user to sign up for event |EventController|
| Display option for user to sign up for waitlist if event is full but waitlist is available |Entrant|
| Displays buttons for entrant to sign up for OR leave the event if user is already registered in event ||

### EventDB
| Responsibility   |  Collaborators |
| :---             | :---           |
| Store the details for the event such as name, dates, poster and preferences | EventController|
| Store and retrieve which entrants have cancelled and which have been choisen from waitlist | Event |

### Event
| Responsibility   |  Collaborators |
| :---             | :---           |
| Contain description of event, poster representation, interests and registration period| EventController |
| Contains who is organizer and list of entrants | Organizer |
| Contains which entrants have cancelled and which have been chosen from waitlist |EntrantProfile|
| Contains which entrants are enrolled ||

### EventController
| Responsibility   |  Collaborators |
| :---             | :---           |
| Store, retrieve, modify and delete event information such as date, status and capacity in Database | EventDB |
| Call image and QR codes to be uploaded to the database| ImageController |
| Logs a user when user cancels from or signs for event | EventRegistrationActivity |
| Logs a user for signing up for event or waitlist | Waitlist |
| Export CSV file of those signed up for the event | Event |
| Set cancelled status for entrants based on the waitlist management |Image|
| Generate QR code on creation of event |Entrant|
||EventOrganizerActivity|
||EventEntrantView|
||EventModificationView|
||EventCreationView|
||ManageWaitlistActivity|
||ManageEventsActivity|

### SendEventNotificationActivity
| Responsibility   |  Collaborators |
| :---             | :---           |
| Displays buttons for organizer to send out notifications to users | NotificationController |
| Display all entrants in the Event to send out notifications if desired | Organizer |
| Display all entrants that were cancelled in event to send out notifications if desired | EventController |
| Display all entrants that are on the waitling list and give option to send notification | WaitingListView|
| Organizer can select specific entrant to receive a particular notification ||

### EventHistoryList
| Responsibility   |  Collaborators |
| :---             | :---           |
|stores events an entrant has joined in |Entrant|
| |event|

### CreatedEventList
| Responsibility   |  Collaborators |
| :---             | :---           |
|List of events created by an organizer|Organizer|
||Event|

### AllEventList
| Responsibility   |  Collaborators |
| :---             | :---           |
|stores all created events |Event|
| |EventController|

### AvailableEventList
| Responsibility   |  Collaborators |
| :---             | :---           |
|stores events that are not full |Event|
| |Waitlist|
| |EventDB|

### FilteredEventList
| Responsibility   |  Collaborators |
| :---             | :---           |
|contains events based on given parameters/keywords |Event|
| |EventDB|

### FilterEventController
| Responsibility   |  Collaborators |
| :---             | :---           |
|Ability to give keyword to then add or remove events to the FilteredEventList|FilteredEventList|
||MainEntrantView|

## WAITLISTS

### ManageWaitlistActivity
| Responsibility   |  Collaborators |
| :---             | :---           |
| Give interface and custom number for a pooling/selection system for entrants on the waitlist |Organizer|
| Display list of entrants joining waitlist | WaitlistController |
| If available, display geolocation of entrants in waitlist|Waitlist|
| Display functionality to cancel entrants who did not accept waitlist |Entrant|
| |EventController|

### WaitlistController
| Responsibility   |  Collaborators |
| :---             | :---           |
| Run pooling/selection of entrants on Organizer's discretion |Organizer|
| Send out offer notification to selected/refused entrants on waitlist on Organizer's discretion |SendEventNotificationActivity|
| Log entrant's acceptance/refusal of offer | WaitlistOfferView | 
| Update registration and waitlist according to response to offer | WaitlistDB |
| Allows/bans registration of a waitlist based on the status/capacity of the waitlist |WaitlistRegistrationActivity|
| | Waitlist |
| | ManageWaitlistActivity |
| |NotificationController|

### WaitlistDB
| Responsibility   |  Collaborators |
| :---             | :---           |
| Stores the waitlists for each event, each waitlist being an array of entrant IDs |WaitlistController|
| Stores capacity of waitlist if exists | Waitlist|
| Updates and retrieves the waitlist ||

### Waitlist
| Responsibility   |  Collaborators |
| :---             | :---           |
|Contains entrants who are waiting for a registration spot for a specific event |Event|
|Ability to add, delete entrants to waitlist| WaitlistController|
|Contains all history of who cancelled and who signed up for waitlist|Entrant|
|Has status on whether or not entrants can sign up for the waitlist i.e. Capacity| Organizer |

### WaitlistOfferView
| Responsibility   |  Collaborators |
| :---             | :---           |
| Display offer message designated to an entrant on the waitlist|WaitlistController|
| Give entrant button options to accept or decline offer |Entrant|
||EntrantProfile|

### WaitlistRegistrationActivity
| Responsibility   |  Collaborators |
| :---             | :---           |
|Allows entrant to sign up OR leave the waitlist |Entrant|
|| WaitlistController |

### WaitListView
| Responsibility   |  Collaborators |
| :---             | :---           |
|Clickable option to go back to MainOrganizerView page|MainOrganizerView|
|Clickable option to go to EventModificationView page|EventModificationView|
|Display clickable options to view waitinglist, invitedlist, enrolled lsit, cancelledlist|WaitList|
|Display option to send notifications to one of the above lists|SendNotificationController|

## ADMINISTRATOR

### NotificationLogView
| Responsibility   |  Collaborators |
| :---             | :---           |
| List notifications |Entrant|
| Each notification displays which organizer sent the view and to whom was the notification destined | NotificationController |
### ManageProfilesActivity
| Responsibility   |  Collaborators |
| :---             | :---           |
| Option to browse profiles |UserProfileController|
| Select which profiles to delete |Administrator|
| Has button or functionality for administrator to delete selected organizer / user profile |MainAdministratorView|
|Displays option to go to notifications, imagelist, event list, user profile list, mainadministratorview|

### ManageEventsActivity
| Responsibility   |  Collaborators |
| :---             | :---           |
| Display all events including the corresponding organizer for the event|EventController|
| Provide option to delete a selected event |Event|
|Displays option to go to notifications, profile, imagelist, user profile list, mainadministratorview|MainAdministratorView|
||Administrator|
||Organizer|


### ManageImagesActivity
| Responsibility   |  Collaborators |
| :---             | :---           |
|Retrieve all images uploaded from organizer |ImageController|
|Display which corresponding event and author (organizer) for the image| Organizer |
|Display option to remove image if necessary|Image|
|Displays option to go to notifications, profile, event list, user profile list, mainadministratorview|MainAdministratorView|
||Event|

## NOTIFICATIONS
### NotificationController
| Responsibility   |  Collaborators |
| :---             | :---           |
| Contain the message of the notification | UserNotificationView |
| Retrieve notification | NotificationLogDB |
| Add notifications to the database| UserProfileController |
| Update, delete and retrieve which users who agree to receiving notifications | User |
| Send notification to user only if they exist in the users who signed up to receive notification |UserNotificationDB| 
| Update who opts in to receiving notifications||

### Notification
| Responsibility   |  Collaborators |
| :---             | :---           |
| Contain the message of the notification | EventNotificationController|
| Contain which user/entrant received the notification | Entrant |
|| Event |
### NotificationLogDB
| Responsibility   |  Collaborators |
| :---             | :---           |
|Stores all notification history sent out from Organizer to User |UserNotificationController|
|Stores timestamp specific notification was sent out |Notification|
|Stores who received and who sent notification||

### UserNotificationDB
| Responsibility   |  Collaborators |
| :---             | :---           |
| Stores which users opted in to receive notifications | User |

### NotificationListView
| Responsibility   |  Collaborators |
| :---             | :---           |
| Displays all notifications sent to entarnts by organizers | NotificationLogDB|
|Option to go back to main menu|MainAdministratorView|

## IMAGES
### Image
| Responsibility   |  Collaborators |
| :---             | :---           |
|Contains a single image for an event|ManageImagesActivity|
|Contains which event the image corresponds to|ImageController|
|Contains who uploaded the image||

### ImageController
| Responsibility   |  Collaborators |
| :---             | :---           |
| Retrieve image from database|Image|
| Remove image from database |ImageDB|

### ImageDB
| Responsibility   |  Collaborators |
| :---             | :---           |
|Stores images from events as well as who uploaded the image |Administrator|
| Ability to delete and add images |ImageController|
||Image|