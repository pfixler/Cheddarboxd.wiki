![image](https://user-images.githubusercontent.com/112025827/220220074-30d3f561-1f23-42e6-82a5-818026cb5ca1.png)




Table users {
  id int [pk, increment]
  username varchar(20)
  password varchar(50)
  first_name varchar(50)
  last_name varchar(50)
  email email
  location varchar(50)
  website varchar(50)
  bio varchar(500)
  // replies boolean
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
  rating float(2)
  content varchar(1000)
  // like boolean
  created_at timestamp
  updated_at timestamp
}

Table lists {
  id int [pk, increment]
  user_id int
  description varchar(1000)
  tags varchar(500)
  public_list boolean
  ranked_list boolean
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

Table watched {
  id int [pk, increment]
  user_id int
  movie_id int
  created_at timestamp
}


Ref: "movies"."id" < "lists_movies"."movie_id"

Ref: "lists"."id" < "lists_movies"."list_id"

Ref: "users"."id" < "reviews"."user_id"

Ref: "movies"."id" < "reviews"."movie_id"

Ref: "users"."id" < "lists"."user_id"

Ref: "movies"."id" < "watched"."movie_id"

Ref: "users"."id" < "watched"."user_id"