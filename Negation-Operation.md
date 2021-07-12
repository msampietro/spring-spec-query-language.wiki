## Negation Operator (**!**)

### Usage

### [**attribute**]**!**[**value**]
.e.g. _/movies?search=ranking!3_

Hibernate: select […] **from movie** movie0_ **where movie0_.ranking<>3**

### [**relatedEntity**].[**attribute**]**!**[**value**]
.e.g. _/movies?search=actors.id!100_

Hibernate: select […] **from movie** movie0_ **inner join movie_actor** actors1_ on movie0_.id=actors1_.movie_id **inner join actor** actor2_ on actors1_.actor_id=actor2_.id **where actor2_.id<>100**

### [**relatedEntity**].[**nestedRelatedEntity/ies**]**!**{[**attribute**]=[**value**]}
.e.g. _/movies?search=actors.relatedGenres!{id=5}_

encoded .e.g: _/movies?search=actors.relatedGenres!%7Bid=4%7D_

Hibernate: select […] **from movie** movie0_ **inner join movie_actor** actors1_ on movie0_.id=actors1_.movie_id **inner join actor** actor2_ on actors1_.actor_id=actor2_.id i**nner join actor_related_genres** relatedgen3_ on actor2_.id=relatedgen3_.related_genre_id **inner join related_genre** relatedgen4_ on relatedgen3_.actor_id=relatedgen4_.id **where relatedgen4_.id<>4**