## Equality Operator (**:**)

### Usage

### [**attribute**]**:**[**value**]
.e.g. _/movies?search=ranking:5_

_Hibernate: select movie0_.id as id1_5_, movie0_.created_at as created_2_5_, movie0_.film_production_company_id as film_pro5_5_, movie0_.name as name3_5_, movie0_.ranking as ranking4_5_ **from movie** movie0_ **where movie0_.ranking=5**_

### [**relatedEntity**].[**attribute**]**:**[**value**]
.e.g. _/movies?search=actors.id:535_

_Hibernate: select movie0_.id as id1_5_, movie0_.created_at as created_2_5_, movie0_.film_production_company_id as film_pro5_5_, movie0_.name as name3_5_, movie0_.ranking as ranking4_5_ **from movie** movie0_ inner join movie_actor actors1_ on movie0_.id=actors1_.movie_id inner join actor actor2_ on actors1_.actor_id=actor2_.id **where actor2_.id=535**_

### [**relatedEntity**].[**nestedRelatedEntity/ies**]**:**{[**attribute**]=[**value**]}
.e.g. _/movies?search=actors.relatedGenres:{id=2}_

encoded .e.g: _/movies?search=actors.relatedGenres:%7Bid=2%7D_

_Hibernate: select movie0_.id as id1_5_, movie0_.created_at as created_2_5_, movie0_.film_production_company_id as film_pro5_5_, movie0_.name as name3_5_, movie0_.ranking as ranking4_5_ **from movie** movie0_ **inner join movie_actor** actors1_ on movie0_.id=actors1_.movie_id **inner join actor** actor2_ on actors1_.actor_id=actor2_.id **inner join actor_related_genres** relatedgen3_ on actor2_.id=relatedgen3_.related_genre_id **inner join related_genre** relatedgen4_ on relatedgen3_.actor_id=relatedgen4_.id **where relatedgen4_.id=2**_