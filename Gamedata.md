## FurniData
### Get FurniData of hotel
```java
FurniData furniData = new FurniData(Hotel.NL);
```
### Get flooritem by type id
```java
FloorItemDetails floorItem = furniData.getFloorItemDetailsByTypeId(3000);
```
### Get wallitem by type id
```java
WallItemDetails wallItem = furniData.getWallItemDetailsByTypeId(3000);
```
### Get item by classname
```java
FurniDetails item = furniData.getFurniDetailsByClassName("shelves_norja");
```
## ProductData
### Get ProductData of hotel
```java
ProductData productData = new ProductData(Hotel.NL);
```
### Get product details by code
```java
ProductData.ProductDetails details = productData.getDetailsByCode("A1 BV2");
```
## FigureData
### Get FigureData
```java
FigureData figureData = new FigureData();
```
## External Variables
### Get External Variables of hotel
```java
Map<String, String> externalVariables = ExternalVariables.getAllExternalVariables(Hotel.NL);
```
## Will be added in later versions:
* [figuremapv2.xml](https://images.habbo.com/gordon/PRODUCTION-202108290230-153064481/figuremapv2.xml)
* [HabboAvatarActions.xml](https://images.habbo.com/gordon/PRODUCTION-202108290230-153064481/HabboAvatarActions.xml)
