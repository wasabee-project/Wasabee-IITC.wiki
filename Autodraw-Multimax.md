# Multimax Basic Usage
Great for drawing a field that maximizes the number of layers using a single spine.

![image](https://user-images.githubusercontent.com/26149601/155912865-415b818f-0617-4753-a05d-dbfbdb778a59.png)

## Options
![image](https://user-images.githubusercontent.com/26149601/155915707-b1a072ce-c923-40d2-85c2-dc1dafbee92e.png)
### Anchor 1 & 2
 * The two main anchors that all your layers will connect back to. The base link will be a link between these two portals.

![image](https://user-images.githubusercontent.com/26149601/155919416-51d5653b-1a08-463c-9a5c-7af7b8951b25.png)

### Add Back Links
 * Having this enabled gives you more fields by throwing links back to the previous spine portal, but doing so can make it more difficult to rethrow the field, so it's off by default.

![image](https://user-images.githubusercontent.com/26149601/155920209-f418f304-1761-4304-b041-0018aa27b0e7.png)

### Insert at End
 * [Self explanatory]
### Use Both Sides
 * If not enabled Wasabee will limit the layers to a single side of the base link, if enabled autodraw will include layers on both sides of the base link

![image](https://user-images.githubusercontent.com/26149601/155921673-197db15a-c232-487e-a97b-87b4b908680d.png)


### Spine
 * What portals should Wasabee use for the spine? This will allow you to either just use all the portals within 

![image](https://user-images.githubusercontent.com/26149601/155911325-f3a15d55-7f1a-4e21-80f7-4d341c2cfaa5.png)

#### All Visible Portals
Self Explanatory, it will include all visible portals in it's calculations

#### All Getkey Markers
It will use only portals that you've set a getkey marker at. Notice how it didn't include all the same portals in the spine as previous images, any only included ones with a GetKey Marker

![image](https://user-images.githubusercontent.com/26149601/155911697-67a7a2ce-e44b-49b4-a639-963c1d22ac4a.png)

#### Zone(s)
You'll also see a list of all your zones, which will include all loaded portals inside an OPs zone.

#### Zone(s) Getkey Markers
You'll also see a list of all your zones with "GetKey: " in front, selecting one will only portals with a GetKey marker that is inside the defined zone.