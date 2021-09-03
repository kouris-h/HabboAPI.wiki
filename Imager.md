## Avatar Imager
### Get image from username
```java
BufferedImage avatarImage = getAvatarImageBuilder(Hotel.NL, "Kouris").buildImage();
```
### Get image from figurestring
```java
BufferedImage avatarImage = getAvatarImageBuilder("hhnl-d8b18f97c708a10b659cd5fb0492fcab").buildImage();
```
### Customize avatar image
```java
BufferedImage avatarImage = getAvatarImageBuilder(Hotel.NL, "Kouris")
        .setSize(AvatarSize.LARGE) // Change size of image
        .setBodyDirection(AvatarDirection.SOUTH) // Change direction body is facing
        .setHeadDirection(AvatarDirection.SOUTHWEST) // Change direction head is facing
        .setAction(AvatarAction.WAVING) // Set avatar action
        .setDrinking(HandItem.WATER) // Make avatar drink a handitem
        .setHolding(HandItem.ICE_CREAM_RADIOACTIVE) // Make avatar hold a handitem
        .setExpression(AvatarExpression.SURPRISED) // Set avatar expression
        .buildImage();
```
Note: setAction, setDrinking and setHolding will cancel each other out only the last applied will be shown
## Guild badge image
### Get image from badgecode
```java
BufferedImage guildBadgeImage = getGuildBadge("b07134t48244s20021s06124t5709414c947a9902bc2f1faa7fdfbaac8c81c");
```