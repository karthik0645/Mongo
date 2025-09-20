# Mongo


ChatGPT
You said:
Angular 7/8 Test

1. Design a small Single Page Application (in Angular 7/8) to manage a list of people.

Create at least three views:

>> list all people

>> edit a person

>> delete a person
ChatGPT said:
Got it 👍 You want a small Angular 7/8 Single Page Application (SPA) that manages a list of people with views for listing, editing, and deleting. I’ll give you a simple step-by-step example:

1. Project Setup
ng new people-app
cd people-app
ng serve -o
2. Generate Components
ng g c components/people-list
ng g c components/edit-person
ng g c components/delete-person
3. Create a Model (person.ts)
Inside src/app/models/person.ts:

export interface Person {
  id: number;
  name: string;
  age: number;
  email: string;
}
4. Create a Service (people.service.ts)
Inside src/app/services/people.service.ts:

import { Injectable } from '@angular/core';
import { Person } from '../models/person';

@Injectable({
  providedIn: 'root'
})
export class PeopleService {
  private people: Person[] = [
    { id: 1, name: 'John Doe', age: 25, email: 'john@example.com' },
    { id: 2, name: 'Jane Smith', age: 30, email: 'jane@example.com' },
    { id: 3, name: 'Mark Wilson', age: 40, email: 'mark@example.com' }
  ];

  getPeople(): Person[] {
    return this.people;
  }

  getPerson(id: number): Person | undefined {
    return this.people.find(p => p.id === id);
  }

  updatePerson(updated: Person) {
    const index = this.people.findIndex(p => p.id === updated.id);
    if (index !== -1) this.people[index] = updated;
  }

  deletePerson(id: number) {
    this.people = this.people.filter(p => p.id !== id);
  }
}
5. Set up Routing (app-routing.module.ts)
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { PeopleListComponent } from './components/people-list/people-list.component';
import { EditPersonComponent } from './components/edit-person/edit-person.component';
import { DeletePersonComponent } from './components/delete-person/delete-person.component';

const routes: Routes = [
  { path: '', component: PeopleListComponent },
  { path: 'edit/:id', component: EditPersonComponent },
  { path: 'delete/:id', component: DeletePersonComponent },
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }
6. People List Component
people-list.component.ts

import { Component } from '@angular/core';
import { PeopleService } from '../../services/people.service';
import { Person } from '../../models/person';

@Component({
  selector: 'app-people-list',
  templateUrl: './people-list.component.html'
})
export class PeopleListComponent {
  people: Person[];

  constructor(private peopleService: PeopleService) {
    this.people = this.peopleService.getPeople();
  }
}
people-list.component.html

<h2>People List</h2>
<table border="1" cellpadding="5">
  <tr>
    <th>Name</th><th>Age</th><th>Email</th><th>Actions</th>
  </tr>
  <tr *ngFor="let person of people">
    <td>{{ person.name }}</td>
    <td>{{ person.age }}</td>
    <td>{{ person.email }}</td>
    <td>
      <a [routerLink]="['/edit', person.id]">Edit</a> | 
      <a [routerLink]="['/delete', person.id]">Delete</a>
    </td>
  </tr>
</table>
7. Edit Person Component
edit-person.component.ts

import { Component } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { PeopleService } from '../../services/people.service';
import { Person } from '../../models/person';

@Component({
  selector: 'app-edit-person',
  templateUrl: './edit-person.component.html'
})
export class EditPersonComponent {
  person: Person | undefined;

  constructor(
    private route: ActivatedRoute,
    private router: Router,
    private peopleService: PeopleService
  ) {
    const id = Number(this.route.snapshot.paramMap.get('id'));
    this.person = this.peopleService.getPerson(id);
  }

  save() {
    if (this.person) {
      this.peopleService.updatePerson(this.person);
      this.router.navigate(['/']);
    }
  }
}
edit-person.component.html

<h2>Edit Person</h2>
<div *ngIf="person">
  <form (ngSubmit)="save()">
    <label>Name: <input [(ngModel)]="person.name" name="name"></label><br>
    <label>Age: <input [(ngModel)]="person.age" name="age" type="number"></label><br>
    <label>Email: <input [(ngModel)]="person.email" name="email"></label><br>
    <button type="submit">Save</button>
  </form>
</div>
8. Delete Person Component
delete-person.component.ts

import { Component } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { PeopleService } from '../../services/people.service';
import { Person } from '../../models/person';

@Component({
  selector: 'app-delete-person',
  templateUrl: './delete-person.component.html'
})
export class DeletePersonComponent {
  person: Person | undefined;

  constructor(
    private route: ActivatedRoute,
    private router: Router,
    private peopleService: PeopleService
  ) {
    const id = Number(this.route.snapshot.paramMap.get('id'));
    this.person = this.peopleService.getPerson(id);
  }

  delete() {
    if (this.person) {
      this.peopleService.deletePerson(this.person.id);
      this.router.navigate(['/']);
    }
  }
}
delete-person.component.html

<h2>Delete Person</h2>
<div *ngIf="person">
  <p>Are you sure you want to delete <b>{{ person.name }}</b>?</p>
  <button (click)="delete()">Yes, Delete</button>
  <button (click)="router.navigate(['/'])">Cancel</button>
</div>
✅ That’s a working Angular 7/8 SPA with:

List View (shows all people)

Edit View (update person details)

Delete View (confirm and delete person)

Do you want me to also add a Create New Person feature so the list can grow, or should I keep it only with list, edit, and delete?

You said:
(b) Node/Mongo Test

Create a RESTful Web Service Using NodeJS and MongoDB (to store Data).

GET /person: Displays a table with a list of people

POST /person: Displays a form to create a single person

PUT /person/{id}: Displays a form through which a person with a specified id parameter can be edited and updated

DELETE /person/{id}: Displays a page through which a person with a specified ID can be deleted

Person collection fields: Name, Age, Gender, Mobile number
ChatGPT said:
Perfect 👍 You want a small NodeJS + MongoDB RESTful Web Service to manage a Person collection with fields (Name, Age, Gender, Mobile number), and routes for GET, POST, PUT, DELETE.
Here’s a clean step-by-step example:

1. Project Setup
mkdir node-mongo-person-app
cd node-mongo-person-app
npm init -y
npm install express mongoose body-parser cors
2. Create Server (server.js)
const express = require('express');
const mongoose = require('mongoose');
const bodyParser = require('body-parser');
const cors = require('cors');

const app = express();
app.use(bodyParser.json());
app.use(cors());

// MongoDB connection
mongoose.connect('mongodb://127.0.0.1:27017/peopleDB', {
  useNewUrlParser: true,
  useUnifiedTopology: true
}).then(() => console.log('✅ MongoDB connected'))
  .catch(err => console.error('❌ MongoDB connection error:', err));

// Person Schema
const personSchema = new mongoose.Schema({
  name: { type: String, required: true },
  age: Number,
  gender: String,
  mobile: String
});

const Person = mongoose.model('Person', personSchema);

//
// Routes
//

// GET /person → list all people
app.get('/person', async (req, res) => {
  try {
    const people = await Person.find();
    res.json(people);
  } catch (err) {
    res.status(500).send(err.message);
  }
});

// POST /person → create new person
app.post('/person', async (req, res) => {
  try {
    const { name, age, gender, mobile } = req.body;
    const newPerson = new Person({ name, age, gender, mobile });
    await newPerson.save();
    res.status(201).json(newPerson);
  } catch (err) {
    res.status(400).send(err.message);
  }
});

// PUT /person/:id → update person by ID
app.put('/person/:id', async (req, res) => {
  try {
    const updated = await Person.findByIdAndUpdate(
      req.params.id,
      req.body,
      { new: true }
    );
    if (!updated) return res.status(404).send('Person not found');
    res.json(updated);
  } catch (err) {
    res.status(400).send(err.message);
  }
});

// DELETE /person/:id → delete person by ID
app.delete('/person/:id', async (req, res) => {
  try {
    const deleted = await Person.findByIdAndDelete(req.params.id);
    if (!deleted) return res.status(404).send('Person not found');
    res.json({ message: 'Person deleted successfully' });
  } catch (err) {
    res.status(500).send(err.message);
  }
});

//
// Start server
//
const PORT = 3000;
app.listen(PORT, () => console.log(`🚀 Server running on http://localhost:${PORT}`));
3. Example API Calls (using Postman / curl)
List all people

GET http://localhost:3000/person
Create new person

POST http://localhost:3000/person
Content-Type: application/json

{
  "name": "John Doe",
  "age": 25,
  "gender": "Male",
  "mobile": "9876543210"
}
Update person

PUT http://localhost:3000/person/634a9c1e1234567890abcdef
Content-Type: application/json

{
  "name": "John Updated",
  "age": 30
}
Delete person

DELETE http://localhost:3000/person/634a9c1e1234567890abcdef
