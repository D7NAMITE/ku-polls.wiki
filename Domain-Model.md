## KU Polls Domain Model
![KU_Polls_Domain_Model](https://github.com/D7NAMITE/ku-polls/assets/33195267/e76a45e2-b3d0-4ba3-b739-9217cada7d4c)

## Components
KU Polls consisted of 4 components included:
* **Question**: Represent the question of the poll.
* **Choice**: Represent the choice of the poll.
* **User**: Represent the authenticated user of the poll.
* **Vote**: Represent the vote from the user of the poll.

## Relations
* **Choice - Question** :
  The Question contains Choices. A Question might have multiple choices but a Choice strictly remains under one Question.
* **Vote - Choice** :
  The Vote was decided from choices. The Vote contained the choice of the specific user for the specific question that the choice is a part of.
* **Vote - User** :
  The Vote contained the User to identify the user who voted the choice. The Vote contained the choice of the specific user for the specific question that the choice is a part of.