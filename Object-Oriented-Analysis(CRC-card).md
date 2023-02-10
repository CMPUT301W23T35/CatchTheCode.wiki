### Player
|  Responsibility   | Collaborators  |
|  ----  | ----  |
|represent a player | Database|
| keeps its corresponding information| Camera|
| | Comment|
| | DisplayPlayerInfoButton|

### Database
|  Responsibility   | Collaborators  |
|  ----  | ----  |
|stores the information of players and QR codes| QrCode|
| | Player|
| | Geolocation|


### QRCode
|  Responsibility   | Collaborators  |
|  ----  | ----  |
| store corresponding QR Code | QrCodeScanner|
| | Database|

### QrCodeScanner
|  Responsibility   | Collaborators  |
|  ----  | ----  |
| Scan photo and process it to return the QrCode| QrCode |
| | ScanningButton|

### Geolocation
|  Responsibility   | Collaborators  |
|  ----  | ----  |
| represent and stores the corresponding information of a location| Database |


### Comment
|  Responsibility   | Collaborators  |
|  ----  | ----  |
|represent and store the corresponding information of a comment | Player|

### Camera
|  Responsibility   | Collaborators  |
|  ----  | ----  |
| Implement with the functionality of taking pictures | QrCodeScanner|

### Profile
|  Responsibility   | Collaborators  |
|  ----  | ----  |
| Displays player's corresponding data | DisplayPlayerInfoButton|
| provides UI to update Player | Player|

### Map
|  Responsibility   | Collaborators  |
|  ----  | ----  |
| Displays nearby QR codes | Database|
| | Geolocation |

### Login
|  Responsibility | Collaborators  |
|  ----  | ----  |
|  Allowing user to login | Player|
| | Database|

### Leaderboard
|  Responsibility | Collaborators  |
|  ----  | ----  |
| Displays top players as a list | Player|
| | Database|

### PlayerSearchPage
|  Responsibility | Collaborators  |
|  ----  | ----  |
| Implements interface to search for other players | Player |
| | Database|

### WriteComment
|Responsibility|Collaborator|
|  ----  | ----  |
|retrieve comment | Database 
|  Send comment to DB for storing| player
|| Comment|
|| Profile |


### ConfirmLogin

|Responsibility|Collaborator|
|  ----  | ----  |
| confirm login| Database
|| player
|| Login


### SearchPlayerButton

|Responsibility|Collaborator|
|  ----  | ----  |
|search for user| Database
|| player  


### DisplayNearbyCodeButton

|Responsibility|Collaborator|
|  ----  | ----  |
|Display nearby QRcode| Database| 
|| QRCode 
|| Map


### ScanningButton

|Responsibility|Collaborator|
|  ----  | ----  |
|Open camera for scanning| Database
|| QRCode


### DisplayPlayerInfoButton

|Responsibility|Collaborator|
|  ----  | ----  |
|represent a Player| Database| 
|| player

### PlayerSearchPage
|Responsibility|Collaborator|
|  ----  | ----  |
|  Implements interface to search for other player| Database
|| player 


![part2_OOA_CRC](https://user-images.githubusercontent.com/90707366/217993677-ac8bd886-872f-4445-b269-c8c6b70f88fd.png)


