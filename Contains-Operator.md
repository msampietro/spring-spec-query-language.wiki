## Contains Operator (**:\*value\***)

### Usage

### [**attribute**]**:**[**\*value\***]
.e.g. _/movies?search=name:\*wars\*

Hibernate: select […] **from movie** movie0_ **where upper(movie0_.name) like ?**

? = %wars%

### [**relatedEntity**].[**attribute**]**:**[**\*value\***]
.e.g. _/movies?search=actors.lastName:\*niro\*

Hibernate: select […] **from movie** movie0_ **inner join movie_actor** actors1_ on movie0_.id=actors1_.movie_id **inner join actor** actor2_ on actors1_.actor_id=actor2_.id **where upper(actor2_.last_name) like ?**

? = %niro%

### [**relatedEntity**].[**nestedRelatedEntity/ies**]**:**{[**attribute**]=[**\*value\***]}
.e.g. _/movies?search=actors.relatedGenres:{name=\*fiction\*}_

encoded .e.g: _/movies?search=actors.relatedGenres:%7Bname=\*fiction\*%7D_

Hibernate: select […] **from movie** movie0_ **inner join movie_actor** actors1_ on movie0_.id=actors1_.movie_id **inner join actor** actor2_ on actors1_.actor_id=actor2_.id **inner join actor_related_genres** relatedgen3_ on actor2_.id=relatedgen3_.related_genre_id **inner join related_genre** relatedgen4_ on relatedgen3_.actor_id=relatedgen4_.id **where upper(relatedgen4_.name) like ?**

? = %fiction%