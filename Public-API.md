## Users
### Get user by name
```java
Users.PublicUser user = Users.getUserByName(Hotel.NL, "Kouris");
```
### Get user by uniqueID
```java
Users.PublicUser user = Users.getUserByUserUniqueId(Hotel.NL, "hhnl-d8b18f97c708a10b659cd5fb0492fcab");
```
### Get badges from user
```java
List<Badges.Badge> badges = user.getBadges();
```
### Get achievements from user
```java
List<Achievements.UserAchievement> achievements = user.getAchievements();
```
### Get friends of user
```java
List<Friends.Friend> friends = user.getFriends();
```
### Get groups of user
```java
List<Groups.UserGroup> groups = user.getGroups();
```
### Get rooms of user
```java
List<Rooms.Room> rooms = user.getRooms();
```
## Rooms
### Get a room by id
```java
Rooms.Room room = Rooms.getRoomById(Hotel.NL, 56214532);
```
### Get group of room (if room has a group)
```java
Groups.Group group = room.getGroup();
```
### Get owner of room
```java
Users.User owner = room.getOwnerProfile();
```
## Groups
### Get group by uniqueID
```java
Groups.Group group = Groups.getGroupFromUniqueID(Hotel.NL, "g-hhnl-7200da94fsfedee012fed01bb1876a1c");
```
### Get members of group
```java
List<Groups.Member> members = group.getMembers();
```
## Achievements
### Get all achievements
```java
List<Achievements.GlobalAchievement> achievements = Achievements.getAllAchievements(Hotel.NL);
```

