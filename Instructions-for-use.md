**You should download [THIS ONE](https://github.com/Konano/Ingress-Field-Design/releases) firstly.**

## To find the HCF

0. First of all you have to know how to use plugins (IITC, drawtool and bookmark).

1. In IITC, you need to manually add multiple portals to the bookmarks. The program will use these portals to find the HFC. The maximum number of portals is 1000 (You can use `Portal List` or [a modified portals2json.user.js](https://github.com/Konano/Ingress-Field-Design/raw/master/portals2json.user.js) to make this step faster).

![Use `Portal List`](https://github.com/Konano/Ingress-Field-Design/blob/master/wiki/01.jpg)

2. Open Folder `HCF`.

3. Export the bookmarks to `portal.txt`.

4. Run `choose.exe`. (If you use Linux, you should compile `choose.cpp` to get the executable file by yourself, after deleting all `system("cls")` in the code)

5. When the program displays some messages, press the `Enter` key.

![Step 5](https://github.com/Konano/Ingress-Field-Design/blob/master/wiki/02.png)

6. Wait for it to complete the search.

7. If it is completed, enter the number of HFC's layers you need, and press the `Enter` key.

![Step 7](https://github.com/Konano/Ingress-Field-Design/blob/master/wiki/03.png)

8. Wait until the program exits automatically, open the `result.txt`, you will find some plans included the drawtool and the bookmarks.

![Step 8](https://github.com/Konano/Ingress-Field-Design/blob/master/wiki/04.jpg)

The program can output 10 smallest, 10 biggest and 30 random plans. 
