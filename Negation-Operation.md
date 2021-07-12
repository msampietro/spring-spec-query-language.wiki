## Negation Operator (**!**)

### Usage

### [**attribute**]**!**[**value**]
.e.g. _/movies?search=ranking!3_

### [**relatedEntity**].[**attribute**]**!**[**value**]
.e.g. _/movies?search=actors.id!100_

### [**relatedEntity**].[**nestedRelatedEntity/ies**]**!**{[**attribute**]=[**value**]}
.e.g. _/movies?search=actors.genres!{id=5}_

encoded .e.g: _/movies?search=actors.genres!%7Bid=4%7D_