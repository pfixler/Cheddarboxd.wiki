### Movies table is subject to change, still not totally sure how importing from a REST API works
* Edit: got spooked by importing api data and just took a static chunk of data (23 cheese related movies to be exact) and put it in my seeder
* will probably revise and add api imports later on

![image](https://user-images.githubusercontent.com/112025827/220439148-9882f9fa-d9c9-429e-bb89-ddc12f1d834a.png)






Table users {
  id int [pk, increment]
  username varchar(20)
  password varchar(50)
  first_name varchar(50)
  last_name varchar(50)
  email email
  bio varchar(500)
  created_at timestamp
  updated_at timestamp
}

Table movies {
  id int [pk, increment]
  imdb_id int
  title varchar(1000)
  tagline varchar(1000)
  overview varchar(1000)
  release_date date
  budget int
  revenue float(2)
  poster_path varchar(1000)
  backdrop_path varchar(1000)
}

Table reviews {
  id int [pk, increment]
  user_id int
  movie_id int
  watched boolean
  watch_date
  rating float(2)
  like boolean
  content varchar(1000)
  created_at timestamp
  updated_at timestamp
}

Table lists {
  id int [pk, increment]
  user_id int
  description varchar(1000)
  public_list boolean
  created_at timestamp
  updated_at timestamp
}

Table lists_movies {
  id int [pk, increment]
  movie_id int
  list_id int
  created_at timestamp
  updated_at timestamp
}

Ref: "users"."id" < "reviews"."user_id"

Ref: "movies"."id" < "reviews"."movie_id"

Ref: "movies"."id" < "lists_movies"."movie_id"

Ref: "lists"."id" < "lists_movies"."list_id"

Ref: "users"."id" < "lists"."user_id"


//not yet
Table watched {
  id int [pk, increment]
  user_id int
  movie_id int
  created_at timestamp
}

Ref: "movies"."id" < "watched"."movie_id"

Ref: "users"."id" < "watched"."user_id"
