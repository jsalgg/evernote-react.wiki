![schema](https://github.com/jsalgg/evernote-react/blob/master/Screen%20Shot%202021-05-21%20at%2012.00.06%20PM.png?raw=true)

# Table Structure for [dbdiagram](https://dbdiagram.io/d)
Table users as U {
  id int [pk, increment] // auto-increment
  username varcharacter
  email varcharacter
  hashedpassword varbinary
  updated_at timestamp
  created_at timestamp
}

Table notebooks as NB {
  id int [pk, increment]
  user_id int
  name varcharacter
  color string
  created_at timestamp
  updated_at timestamp
}

Table notes as N {
  id int [pk, increment]
  user_id int
  title varcharacter
  body text
  notebook_id ing
  updated_at timestamp
  created_at timestamp
}
 
 Table tags as T {
   id int [pk, increment]
   tag_name varcharacter
 }

Table tags_notes{
  tag_id int
  notes_id int
}
Table tags_notebooks{
tag_id int
  notebook_id int
  
}

Ref: "notes"."notebook_id" < "notebooks"."id"

Ref: "tags_notebooks"."notebook_id" < "notebooks"."id"

Ref: "tags_notes"."notes_id" < "notes"."id"

Ref: "tags"."id" < "tags_notebooks"."tag_id"

Ref: "tags"."id" < "tags_notes"."tag_id"

Ref: "users"."id" < "notes"."user_id"

Ref: "users"."id" < "notebooks"."user_id"