### UserSignUp
| Responsibility | Collaborators |
| :--- | :--- |
| Gives user the sign up ability by entering information such as name and email |Entrant|
| User selects whether or not they want to sign up as an organizer or as a participant |ModifyEntrantProfile|
| Unique identification via device instead of username and password. | |

### Entrant
| Responsibility | Collaborators |
| :--- | :--- |
| Defines entrant capabilities to interact with profile | EntrantProfile |
| Accept/Decline offer from waitlist| WaitlistOffer|
| View event information and opt for notifications| Event |
| Cancel/Register for events | EventRegistration |
| Register/opt-out of waitlist for events | WaitlistRegistration |
| Query events based on preferences ||

### ModifyEntrantProfile
| Responsibility   |  Collaborators |
| :---             | :---           |
| Allow user to update on speciic fields such as name, email, preferences and location|Entrant|
| Give user ability to delete profile | EntrantProfile |
|Ability to subsrcibe or opt-out for notifications from organizers and/or administrator||

### EntrantProfile
| Responsibility   |  Collaborators |
| :---             | :---           |
| Contains entrant data such as name, email and geolocation | Entrant |
| | ModifyEntrantProfile |

### EventCreation
| Responsibility   |  Collaborators |
| :---             | :---           |
| Defines the organizer's ability to create an event based on the description, poster image and preferences|Organizer|
| Sets registration period|Waitlist| 
|Optionally enalble/disable geolocation requirement|Event|
|Optinally limit entrant capacity for both waitlist and event||

### EventModification
| Responsibility   |  Collaborators |
| :---             | :---           |
|Allow organizer to update the event poster|Organizer|
||Event|

### EventManager
| Responsibility   |  Collaborators |
| :---             | :---           |
|Logs when a user cancels/resigns from event|EventRegistration|
|Logs when a user signs up for event or waitlist|Waitlist|
|Update event status based on criteria such as registration deadlines and entrant capacity|Event|
|Triggers waitlist selection procdure on organizer's discression | WaitlistSelectionManager|
|Allows organizer to modify waitlist and event capacity||
| Triggers notification sendouts to entrants based on event status on organizer's discretion||

### Event
| Responsibility   |  Collaborators |
| :---             | :---           |
| Contain description of event, poster representation, interests and registration period|Admin|
| Contains who is organizer and list of entrants | Organizer |
| Contains which entrants have cancelled and which have been chosen from waitlist |EntrantProfile|
| Contains which entrants are enrolled ||

### EventRegistration
| Responsibility   |  Collaborators |
| :---             | :---           |
| Defines the ability for an entrant to sign up for OR leave the event. | EventManager | ||EntrantProfile|
||Event |
||Entrant|


### WaitlistSelectionManager
| Responsibility   |  Collaborators |
| :---             | :---           |
| Run pooling/selection of entrants on Organizer's discretion |Organizer|
| Send out offer notification to selected/refused entrants on waitlist on Organizer's discretion|Waitlist|
| Log entrant's acceptance/refusal of offer |WaitlistOffer| 
| Update registration and waitlist according to response to WaitlistOffer |Entrant|

### Waitlist
| Responsibility   |  Collaborators |
| :---             | :---           |
|Contains entrants who are waiting for a registration spot for a specific event |Event|
|Ability to add, delete entrants to waitlist| WaitlistSelectionManager|
|Contains all history of who cancelled and who signed up for waitlist|Entrant|
|Has status on whether or not entrants can sign up for the waitlist i.e. Capacity| Organizer |

### WaitlistManager
| Responsibility | Collaborators |
| :--- | :--- |
|Allows/bans registration of waitlist based on the status/capacity of the waitlist|WaitlistRegistration|
| |Waitlist|

### WaitlistOffer
| Responsibility   |  Collaborators |
| :---             | :---           |
|A notification message designated to an entrant on the waitlist|WaitlistSelectionManager|
|Give entrant option to accept or decline offer|Entrant|
||EntrantProfile|

### WaitlistNotification
| Responsibility   |  Collaborators |
| :---             | :---           |
|General message/notification to entrants on the waitlist on the status of the specific event on discretion of the Organizer | Organizer |
||WaitlistSelectionManager|

### WaitlistRegistration
| Responsibility   |  Collaborators |
| :---             | :---           |
|Allows entrant to sign up OR leave the waitlist |Entrant|
|| Registration |
