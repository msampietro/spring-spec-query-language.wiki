## Equality Operator (**:**)

### Usage

### [**attribute**]**:**[**value**]
.e.g. _/movies?search=ranking:5_

### [**relatedEntity**].[**attribute**]**:**[**value**]
.e.g. _/movies?search=actors.id:535_

### [**relatedEntity**].[**nestedRelatedEntity/ies**]**:**{[**attribute**]=[**value**]}
.e.g. _/movies?search=actors.genres:{id=2}_

encoded .e.g: _/movies?search=actors.genres:%7Bid=2%7D_