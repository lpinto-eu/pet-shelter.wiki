## Operations

### Operations on a resource group

| Operation | Description
| ---- |:----
GET | Retrieves a list of resources. 
POST | Create a new resource. Full resource data must be provided

### Operations on a single resource

&lt;resource-name&gt;/:id

| Operation | Description
| ---- |:----
GET    | Retrieves or a single resource for the given ID 
PUT    | Update data on a single resource 
DELETE | Remove a given resource from the system. 

## Entities

| Name | Description
| ---- |:----
user | Application user
session | Application user's session
animal | A registered animal on the system
organization | An animal shelter institution

## Data Structures

### Animal

| Property | Type | Description
| ---- |---- |:----
id | Integer |
name | String |
age | Integer | 
species | String | Free text area to specify the species
breed | String | Free text area to specify the breed
drugs | String | Free text area to store drugs prescription
cTime | Date | Time of creation on the system
sterilised | Boolean | Represents the capability to reproduce. 
foto | String(base64) | A picture
notes | String | Free text area













