```javascript 
{
 entities: {
   users: {
     1:{
       id: 1,
       username: "DisneyOwnsStarWarsLMAO",
       annotationsAuthoredIds :[1, 2]
     }
   },
   artists: {
     7:{
       id: 7,
       name: "Elsa",
       picture_url: "www.pictures.com/elsa"
     }
   },
   albums: {
     2:{
       id: 2,
       title: "Frozen Soundtrack",
       artist_id: 7,
       cover_img_url: "www.albumcovers.com/frozen"
     }
   },
   songs: {
     4:{
       id: 4,
       title: "Let it go",
       artist_id: 7,
       album_id: 2,
       lyrics: "Let it go, Let it go, Can't hold it back anymore.
                Let it go, let it go, Turn away and slam the door",
       lines: [1, 2]
     }
   },
   Album_comments: {
     3:{
       id: 3,
       user_id: 1,
       album_id: 2,
       body: "This album been on repeat the whole time thanks to my kids"
     }
   },
   Song_comments: {
     3:{
       id: 3,
       user_id: 1,
       song_id: 4,
       body: "This song legit plays in my dreams it's lowkey horrifying"
     }
   },
   annotations: {
     3:{
       id: 3,
       user_id: 1,
       song_id: 4,
       body: "The meaning of this line is to let it goooo",
       highlighted_lines: [1]
     }
   }
 }
 errors: {
    login: ["Incorrect username/password combination"],
    annotationForm: ["Annotation can't be blank"],
    commentForm: ["Comment can't be blank"]
  },
  session: { currentUserId: 1 }
}
```