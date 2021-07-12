## Collection Contains Operator (**-**)

Special Operator for @ElementCollection attributes.
.e.g:
@ElementCollection
private Set<String> nicknames = new HashSet<>();

### Usage

### [**collection**]**-**[**value**]
.e.g. _/movies?search=tags-cars

Hibernate: select […] **from movie** movie0_ **inner join movie_tags** tags1_ on movie0_.id=tags1_.movie_id **where tags1_.tags=?**

### [**relatedEntity**]**-**{[**collection**]=[**value**]}
.e.g. _/movies?search=actors-{nicknames=rock}_

encoded .e.g: _/movies?search=actors-%7Bnicknames=rock%7D_

Hibernate: select […] **from movie** movie0_ **inner join movie_actor** actors1_ on movie0_.id=actors1_.movie_id **inner join actor** actor2_ on actors1_.actor_id=actor2_.id **inner join actor_nicknames** nicknames3_ on actor2_.id=nicknames3_.actor_id **where nicknames3_.nicknames=?**

### [**relatedEntity**].[**nestedRelatedEntity/ies**]**-**{[**collection**]=[**value**]}
.e.g. _/movies?search=reviews.reviewCategory-{hashTags=lasersabers}_

encoded .e.g: _/movies?search=reviews.reviewCategory-%7BhashTags=lasersabers%7D_

Hibernate: select […] **from movie** movie0_ **inner join review** reviews1_ on movie0_.id=reviews1_.movie_id **inner join review_category** reviewcate2_ on reviews1_.review_category_id=reviewcate2_.id **inner join review_category_hash_tags** hashtags3_ on reviewcate2_.id=hashtags3_.review_category_id **where hashtags3_.hash_tags=?**