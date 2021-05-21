

Table Structure for [dbdiagram](https://dbdiagram.io/d)
* ```````Table users as U {```````
*   ```````id int [pk, increment] // auto-increment```````
*   ```````username varcharacter```````
*   ```````email varcharacter```````
*   ```````hashedpassword varbinary```````
*   ```````updated_at timestamp```````
*   ```````created_at timestamp```````
* ```````}```````

* ```````Table notebooks as NB {```````
*   ```````id int [pk, increment]```````
*   ```````name varcharacter```````
*   ```````color string```````
*   ```````created_at timestamp```````
*   ```````updated_at timestamp```````
* ```````}```````

* ```````Table notes as N {```````
*   ```````id int [pk, increment]```````
*   ```````title varcharacter```````
*   ```````body text```````
*   ```````notebook_id ing```````
*   ```````updated_at timestamp```````
*   ```````created_at timestamp```````
* ```````}```````
**   
*  ```````Table tags as T {```````
*    ```````id int [pk, increment]```````
*    ```````tag_name varcharacter```````
*    ```````notebook_id int```````
*    ```````note_id varcharacter```````
*  ```````}```````



```````Ref: "notes"."notebook_id" < "notebooks"."id"```````

```````Ref: "tags"."notebook_id" < "notebooks"."id"```````

```````Ref: "tags"."note_id" < "notes"."id"```````