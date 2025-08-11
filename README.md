# Complete Angular Study Guide - II M.Sc. CS - Distributed Technologies

## Table of Contents
1. [Angular Environment Setup](#angular-environment-setup)
2. [Creating Your First Angular Project](#creating-your-first-angular-project)
3. [Angular Elements and Project Structure](#angular-elements-and-project-structure)
4. [Project Execution](#project-execution)
5. [Angular Flex Layout](#angular-flex-layout)
6. [Components Deep Dive](#components-deep-dive)
7. [Component Communication](#component-communication)
8. [Front-End Development Tools](#front-end-development-tools)
9. [Event Handling](#event-handling)
10. [Navigation and Routing](#navigation-and-routing)
11. [Services](#services)
12. [HTTP Client](#http-client)

---

## Angular Environment Setup

Think of setting up Angular like preparing a kitchen before cooking - you need all the right tools in the right places.

### Prerequisites
Before we begin, you need Node.js installed on your computer. Node.js is like the engine that powers Angular development tools.

**Step 1: Install Node.js**
- Download Node.js from [nodejs.org](https://nodejs.org/)
- Choose the LTS (Long Term Support) version
- This automatically installs npm (Node Package Manager) which is like a toolbox for JavaScript libraries

**Step 2: Install Angular CLI**
The Angular CLI (Command Line Interface) is your main tool for creating and managing Angular projects. Think of it as your personal assistant for Angular development.

```bash
npm install -g @angular/cli
```

The `-g` flag installs it globally, meaning you can use it from anywhere on your computer.

**Step 3: Verify Installation**
```bash
ng version
```

This command shows you which version of Angular CLI is installed, confirming everything is working correctly.

---

## Creating Your First Angular Project

Creating an Angular project is like setting up the foundation and basic structure of a house. The Angular CLI does most of the heavy lifting for you.

### The Creation Process

```bash
ng new my-first-app
```

When you run this command, Angular asks you several questions:
- **Would you like to add Angular routing?** Say "yes" - routing helps you navigate between different pages
- **Which stylesheet format would you like to use?** Choose CSS for now (you can always change this later)

### What Happens Behind the Scenes?
Angular creates a complete project structure with:
- Configuration files (like blueprints for your project)
- Source code folders (where you'll write your application)
- Testing setup (tools to make sure your code works correctly)
- Build tools (programs that prepare your code for the web)

### Navigate to Your Project
```bash
cd my-first-app
```

Think of this like entering the folder where your new Angular house lives.

---

## Angular Elements and Project Structure

Understanding Angular's project structure is like learning the layout of a well-organized office building. Each folder has a specific purpose.

### Key Folders and Files

**src/app/** - This is your main workspace
- `app.component.ts` - The main component (like the reception desk of your building)
- `app.component.html` - The template (what users see)
- `app.component.css` - The styling (how it looks)
- `app.module.ts` - The module file (organizes everything together)

**src/assets/** - Static files like images and documents

**src/environments/** - Configuration for different deployment environments (development vs production)

**package.json** - Lists all the dependencies (like a shopping list of tools your project needs)

**angular.json** - Main configuration file (the master blueprint of your project)

### Understanding the App Component Structure

```typescript
// app.component.ts - The TypeScript class
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',           // How you use this component in HTML
  templateUrl: './app.component.html',  // Points to the HTML template
  styleUrls: ['./app.component.css']    // Points to the CSS styles
})
export class AppComponent {
  title = 'my-first-app';         // A property that holds data
}
```

Think of a component as a custom HTML element that you create. Just like `<div>` or `<p>` are HTML elements, `<app-root>` becomes your custom element.

---

## Project Execution

Running your Angular project is like turning on the lights in your newly built house to see how everything looks.

### Development Server
```bash
ng serve
```

This command:
- Compiles your TypeScript code into JavaScript
- Starts a local web server (usually at http://localhost:4200)
- Watches for file changes and automatically refreshes the browser
- Shows compilation errors in the terminal

### Understanding the Build Process
When you run `ng serve`, Angular goes through several steps:

1. **TypeScript Compilation**: Converts your TypeScript code to JavaScript
2. **Template Processing**: Processes your HTML templates and combines them with components
3. **Style Processing**: Handles your CSS and applies any preprocessing
4. **Bundling**: Combines all files into optimized bundles
5. **Serving**: Makes everything available through a local web server

### Production Build
```bash
ng build --prod
```

This creates an optimized version of your app for deployment, like preparing your house for visitors by cleaning and organizing everything perfectly.

---

## Angular Flex Layout

Angular Flex Layout is like having a smart interior designer that automatically arranges furniture (your content) in the most efficient way possible, adapting to different room sizes (screen sizes).

### Installation
```bash
npm install @angular/flex-layout
```

### Import in Module
```typescript
import { FlexLayoutModule } from '@angular/flex-layout';

@NgModule({
  imports: [FlexLayoutModule],
  // ... other module configuration
})
```

### Basic Flex Concepts

**Container and Items**: Think of a flex container as a shelf, and flex items as books on that shelf. The shelf (container) decides how the books (items) are arranged.

### Common Flex Directives

**fxLayout** - Defines the main axis direction
```html
<div fxLayout="row">          <!-- Items side by side -->
<div fxLayout="column">       <!-- Items stacked vertically -->
<div fxLayout="row wrap">     <!-- Items wrap to next line when needed -->
```

**fxFlex** - Controls how much space an item takes
```html
<div fxFlex="30">    <!-- Takes 30% of available space -->
<div fxFlex="grow">  <!-- Grows to fill remaining space -->
<div fxFlex="none">  <!-- Doesn't grow or shrink -->
```

**fxLayoutAlign** - Controls alignment
```html
<div fxLayout="row" fxLayoutAlign="center center">  <!-- Centers everything -->
<div fxLayout="row" fxLayoutAlign="space-between center">  <!-- Spreads items apart -->
```

### Responsive Design
```html
<div fxLayout="row" fxLayout.xs="column" fxLayout.sm="column">
  <!-- Row on large screens, column on small screens -->
</div>
```

The `.xs` and `.sm` suffixes make your layout adapt to different screen sizes, like furniture that rearranges itself for different room sizes.

---

## Components Deep Dive

Components are the heart of Angular applications. Think of them as LEGO blocks - each component is a self-contained piece that you can combine to build complex applications.

### What is a Component?
A component controls a portion of the screen called a view. It consists of:
- **TypeScript Class**: Contains the logic and data
- **HTML Template**: Defines what the user sees
- **CSS Styles**: Controls how it looks

### Creating a Component
```bash
ng generate component user-profile
```

This creates four files:
- `user-profile.component.ts` (the class)
- `user-profile.component.html` (the template)
- `user-profile.component.css` (the styles)
- `user-profile.component.spec.ts` (tests)

### Component Anatomy
```typescript
import { Component, OnInit } from '@angular/core';

@Component({
  selector: 'app-user-profile',
  templateUrl: './user-profile.component.html',
  styleUrls: ['./user-profile.component.css']
})
export class UserProfileComponent implements OnInit {
  
  // Properties (data that the component holds)
  userName: string = 'John Doe';
  userEmail: string = 'john@example.com';
  isLoggedIn: boolean = true;
  
  // Constructor (runs when component is created)
  constructor() { }
  
  // ngOnInit (runs after component is initialized)
  ngOnInit(): void {
    console.log('User profile component is ready!');
  }
  
  // Methods (functions that the component can perform)
  updateProfile(): void {
    console.log('Updating profile...');
  }
}
```

### Template Syntax
```html
<!-- user-profile.component.html -->
<div class="user-profile">
  <!-- Interpolation: Display component data -->
  <h2>Welcome, {{userName}}!</h2>
  <p>Email: {{userEmail}}</p>
  
  <!-- Property Binding: Bind component properties to HTML attributes -->
  <img [src]="userAvatarUrl" [alt]="userName">
  
  <!-- Event Binding: Listen to HTML events -->
  <button (click)="updateProfile()">Update Profile</button>
  
  <!-- Conditional Rendering: Show content based on conditions -->
  <div *ngIf="isLoggedIn">
    <p>You are currently logged in.</p>
  </div>
  
  <!-- Loop Rendering: Display lists of data -->
  <ul>
    <li *ngFor="let hobby of userHobbies">{{hobby}}</li>
  </ul>
</div>
```

### Component Lifecycle
Components go through different phases during their existence, like a person going through life stages:

1. **ngOnInit**: Component is born and ready to use
2. **ngOnChanges**: Component receives new data from parent
3. **ngOnDestroy**: Component is about to be removed

```typescript
export class UserProfileComponent implements OnInit, OnDestroy {
  
  ngOnInit(): void {
    // Initialize component (like setting up a new apartment)
    this.loadUserData();
  }
  
  ngOnDestroy(): void {
    // Clean up resources (like cleaning before moving out)
    this.unsubscribeFromServices();
  }
}
```

---

## Component Communication

Components need to talk to each other, just like family members need to communicate. Angular provides several ways for components to share information.

### Parent to Child Communication (@Input)

Think of this like a parent giving instructions or gifts to a child.

**Parent Component (app.component.ts)**:
```typescript
export class AppComponent {
  parentMessage: string = "Hello from parent!";
  userInfo = {
    name: "Alice",
    age: 25
  };
}
```

**Parent Template (app.component.html)**:
```html
<app-child 
  [message]="parentMessage" 
  [user]="userInfo">
</app-child>
```

**Child Component (child.component.ts)**:
```typescript
import { Component, Input } from '@angular/core';

export class ChildComponent {
  @Input() message: string = '';  // Receives data from parent
  @Input() user: any;            // Receives user object from parent
  
  ngOnInit() {
    console.log('Received message:', this.message);
    console.log('Received user:', this.user);
  }
}
```

**Child Template (child.component.html)**:
```html
<div>
  <p>{{message}}</p>
  <p>User: {{user.name}} ({{user.age}} years old)</p>
</div>
```

### Child to Parent Communication (@Output)

This is like a child reporting back to a parent about what happened.

**Child Component**:
```typescript
import { Component, Output, EventEmitter } from '@angular/core';

export class ChildComponent {
  @Output() messageEvent = new EventEmitter<string>();  // Creates an event emitter
  @Output() userClicked = new EventEmitter<any>();
  
  sendMessage() {
    this.messageEvent.emit("Hello from child!");  // Sends message to parent
  }
  
  onUserClick(user: any) {
    this.userClicked.emit(user);  // Sends user data to parent
  }
}
```

**Child Template**:
```html
<button (click)="sendMessage()">Send Message to Parent</button>
<button (click)="onUserClick(user)">User Clicked</button>
```

**Parent Component**:
```typescript
export class AppComponent {
  receiveMessage(message: string) {
    console.log('Received from child:', message);
  }
  
  onUserClicked(user: any) {
    console.log('User clicked:', user);
  }
}
```

**Parent Template**:
```html
<app-child 
  (messageEvent)="receiveMessage($event)"
  (userClicked)="onUserClicked($event)">
</app-child>
```

### Service Communication

When components that aren't directly related need to communicate, they use a service - like a postal service that delivers messages between different houses.

**Shared Service (message.service.ts)**:
```typescript
import { Injectable } from '@angular/core';
import { Subject } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class MessageService {
  private messageSource = new Subject<string>();
  currentMessage = this.messageSource.asObservable();
  
  changeMessage(message: string) {
    this.messageSource.next(message);  // Broadcasts message to all subscribers
  }
}
```

**Component A (sends messages)**:
```typescript
export class ComponentA {
  constructor(private messageService: MessageService) {}
  
  sendMessage() {
    this.messageService.changeMessage("Hello from Component A!");
  }
}
```

**Component B (receives messages)**:
```typescript
export class ComponentB implements OnInit, OnDestroy {
  message: string = '';
  private subscription: any;
  
  constructor(private messageService: MessageService) {}
  
  ngOnInit() {
    this.subscription = this.messageService.currentMessage.subscribe(
      message => this.message = message
    );
  }
  
  ngOnDestroy() {
    this.subscription.unsubscribe();  // Important: prevent memory leaks
  }
}
```

---

## Front-End Development Tools

Angular comes with powerful development tools that make building applications easier, like having a well-equipped workshop for crafting furniture.

### Angular DevTools (Browser Extension)

This browser extension lets you inspect your Angular application while it's running, like having X-ray vision to see inside your app.

**Installation**: Search for "Angular DevTools" in your browser's extension store.

**Features**:
- **Component Explorer**: See all your components in a tree structure
- **Component Properties**: View and edit component data in real-time
- **Performance Profiler**: Find performance bottlenecks
- **Dependency Injection Tree**: Understand how services are connected

### Angular CLI Commands

The CLI is like a Swiss Army knife with tools for every development task:

```bash
# Generate new components, services, modules, etc.
ng generate component my-component
ng generate service my-service
ng generate module my-module

# Build the application
ng build                    # Development build
ng build --prod            # Production build

# Run tests
ng test                    # Unit tests
ng e2e                     # End-to-end tests

# Lint your code (check for code style issues)
ng lint

# Update Angular and dependencies
ng update
```

### Code Editor Setup (VS Code Recommended)

Essential extensions for Angular development:
- **Angular Language Service**: Provides IntelliSense for templates
- **Angular Snippets**: Quick code templates
- **TypeScript Importer**: Auto-imports TypeScript modules
- **Prettier**: Code formatter
- **Auto Rename Tag**: Automatically renames paired HTML tags

### Development Server Features

When you run `ng serve`, you get several helpful development features:
- **Hot Reload**: Automatically refreshes browser when you save files
- **Error Display**: Shows compilation errors in browser
- **Source Maps**: Lets you debug TypeScript code in browser
- **Proxy Configuration**: Can redirect API calls during development

---

## Event Handling

Event handling in Angular is like setting up different ways for users to interact with your application - clicking buttons, typing in forms, moving the mouse, etc.

### Basic Event Binding

The syntax `(event)="method()"` tells Angular to listen for specific events and execute methods when they occur.

```html
<!-- Click Events -->
<button (click)="handleClick()">Click Me</button>
<button (click)="handleClickWithData('Hello')">Click with Data</button>

<!-- Input Events -->
<input (input)="handleInput($event)" placeholder="Type something...">
<input (keyup)="handleKeyUp($event)" placeholder="Press keys...">
<input (keyup.enter)="handleEnter()" placeholder="Press Enter...">

<!-- Mouse Events -->
<div (mouseenter)="handleMouseEnter()" 
     (mouseleave)="handleMouseLeave()">
  Hover over me!
</div>

<!-- Form Events -->
<form (submit)="handleSubmit($event)">
  <input [(ngModel)]="username" name="username">
  <button type="submit">Submit</button>
</form>
```

### Component Event Methods

```typescript
export class EventExampleComponent {
  username: string = '';
  message: string = '';
  
  // Handle simple click
  handleClick(): void {
    console.log('Button was clicked!');
    this.message = 'You clicked the button!';
  }
  
  // Handle click with custom data
  handleClickWithData(data: string): void {
    console.log('Received data:', data);
    this.message = `You sent: ${data}`;
  }
  
  // Handle input changes
  handleInput(event: Event): void {
    const target = event.target as HTMLInputElement;
    console.log('Current input value:', target.value);
    this.message = `You typed: ${target.value}`;
  }
  
  // Handle specific key presses
  handleKeyUp(event: KeyboardEvent): void {
    console.log('Key pressed:', event.key);
    if (event.key === 'Escape') {
      this.clearMessage();
    }
  }
  
  // Handle Enter key specifically
  handleEnter(): void {
    console.log('Enter key was pressed');
    this.message = 'You pressed Enter!';
  }
  
  // Handle form submission
  handleSubmit(event: Event): void {
    event.preventDefault();  // Prevent default form submission
    console.log('Form submitted with username:', this.username);
    this.message = `Welcome, ${this.username}!`;
  }
  
  // Handle mouse events
  handleMouseEnter(): void {
    this.message = 'Mouse is over the element';
  }
  
  handleMouseLeave(): void {
    this.message = 'Mouse left the element';
  }
  
  // Utility method
  clearMessage(): void {
    this.message = '';
  }
}
```

### Event Object and Event Data

When an event occurs, Angular passes an event object that contains information about what happened:

```typescript
handleDetailedEvent(event: Event): void {
  console.log('Event type:', event.type);
  console.log('Event target:', event.target);
  console.log('Event timestamp:', event.timeStamp);
  
  // For input events, get the input value
  if (event.target instanceof HTMLInputElement) {
    console.log('Input value:', event.target.value);
  }
}

handleKeyboardEvent(event: KeyboardEvent): void {
  console.log('Key:', event.key);
  console.log('Key code:', event.keyCode);
  console.log('Ctrl key pressed:', event.ctrlKey);
  console.log('Shift key pressed:', event.shiftKey);
}

handleMouseEvent(event: MouseEvent): void {
  console.log('Mouse position:', event.clientX, event.clientY);
  console.log('Button clicked:', event.button);
}
```

### Custom Events

You can create your own custom events for component communication:

```typescript
// Child component
export class CustomEventComponent {
  @Output() customEvent = new EventEmitter<any>();
  
  triggerCustomEvent(): void {
    const eventData = {
      message: 'Custom event triggered!',
      timestamp: new Date(),
      userId: 123
    };
    
    this.customEvent.emit(eventData);  // Emit custom event with data
  }
}
```

```html
<!-- Parent template -->
<app-custom-event (customEvent)="handleCustomEvent($event)"></app-custom-event>
```

```typescript
// Parent component
handleCustomEvent(eventData: any): void {
  console.log('Received custom event:', eventData);
  // Handle the custom event data
}
```

---

## Navigation and Routing

Routing in Angular is like having a GPS system for your application - it helps users navigate between different views or "pages" of your single-page application.

### Setting Up Routing

When creating a new project, Angular asks if you want routing. If you said yes, you already have basic routing set up. If not, you can add it later.

### Basic Routing Configuration

**app-routing.module.ts** (The route configuration file):
```typescript
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { HomeComponent } from './home/home.component';
import { AboutComponent } from './about/about.component';
import { ContactComponent } from './contact/contact.component';
import { PageNotFoundComponent } from './page-not-found/page-not-found.component';

const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },  // Default route
  { path: 'home', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: 'contact', component: ContactComponent },
  { path: '**', component: PageNotFoundComponent }  // Wildcard route (404 page)
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }
```

Think of routes like a directory in a building - each path leads to a specific room (component).

### Router Outlet

**app.component.html**:
```html
<nav>
  <a routerLink="/home" routerLinkActive="active">Home</a>
  <a routerLink="/about" routerLinkActive="active">About</a>
  <a routerLink="/contact" routerLinkActive="active">Contact</a>
</nav>

<!-- This is where the routed components will be displayed -->
<router-outlet></router-outlet>
```

The `<router-outlet>` is like a picture frame that displays different pictures (components) based on the current route.

### Navigation Methods

**Using routerLink in Templates**:
```html
<!-- Simple navigation -->
<a routerLink="/about">Go to About</a>

<!-- Navigation with parameters -->
<a [routerLink]="['/user', userId]">View User Profile</a>

<!-- Navigation with query parameters -->
<a [routerLink]="['/products']" [queryParams]="{category: 'electronics', sort: 'price'}">
  Electronics
</a>

<!-- Programmatic navigation button -->
<button (click)="navigateToContact()">Contact Us</button>
```

**Programmatic Navigation in Component**:
```typescript
import { Router } from '@angular/router';

export class NavigationComponent {
  constructor(private router: Router) {}
  
  navigateToContact(): void {
    this.router.navigate(['/contact']);
  }
  
  navigateWithParams(): void {
    this.router.navigate(['/user', 123]);  // Navigate to /user/123
  }
  
  navigateWithQueryParams(): void {
    this.router.navigate(['/products'], {
      queryParams: { category: 'electronics', sort: 'price' }
    });  // Navigate to /products?category=electronics&sort=price
  }
  
  goBack(): void {
    // Navigate back in browser history
    window.history.back();
  }
}
```

### Route Parameters

Sometimes you need to pass data through the URL, like showing a specific user's profile.

**Route with Parameters**:
```typescript
const routes: Routes = [
  { path: 'user/:id', component: UserProfileComponent },
  { path: 'product/:id/:category', component: ProductDetailComponent }
];
```

**Accessing Parameters in Component**:
```typescript
import { ActivatedRoute } from '@angular/router';

export class UserProfileComponent implements OnInit {
  userId: string = '';
  
  constructor(private route: ActivatedRoute) {}
  
  ngOnInit(): void {
    // Get parameter from URL
    this.userId = this.route.snapshot.paramMap.get('id') || '';
    
    // Alternative: Subscribe to parameter changes (for dynamic routes)
    this.route.paramMap.subscribe(params => {
      this.userId = params.get('id') || '';
      this.loadUserData(this.userId);
    });
  }
  
  loadUserData(id: string): void {
    console.log('Loading data for user:', id);
    // Load user data based on ID
  }
}
```

### Route Guards

Guards protect routes like security checkpoints. They can prevent users from accessing certain pages.

**Auth Guard Service**:
```typescript
import { Injectable } from '@angular/core';
import { CanActivate, Router } from '@angular/router';

@Injectable({
  providedIn: 'root'
})
export class AuthGuard implements CanActivate {
  
  constructor(private router: Router) {}
  
  canActivate(): boolean {
    const isLoggedIn = localStorage.getItem('userToken') !== null;
    
    if (isLoggedIn) {
      return true;  // Allow access
    } else {
      this.router.navigate(['/login']);  // Redirect to login
      return false;  // Deny access
    }
  }
}
```

**Using Guards in Routes**:
```typescript
const routes: Routes = [
  { path: 'login', component: LoginComponent },
  { 
    path: 'dashboard', 
    component: DashboardComponent, 
    canActivate: [AuthGuard]  // Protect this route
  }
];
```

---

## Services

Services in Angular are like specialized helpers or utilities that provide specific functionality to your application. Think of them as the "support staff" that components can call upon when they need help with tasks like fetching data, managing user authentication, or handling complex business logic.

### What are Services?

Services are singleton classes that are designed to be reusable across multiple components. They follow the principle of "separation of concerns" - components handle the user interface, while services handle data and business logic.

### Creating a Service

```bash
ng generate service services/user
```

This creates a service file that looks like this:

**user.service.ts**:
```typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'  // Makes this service available throughout the app
})
export class UserService {
  
  constructor() { }
  
  // Service methods go here
}
```

The `@Injectable` decorator tells Angular that this class can have dependencies injected into it, and `providedIn: 'root'` makes it a singleton available everywhere.

### Building a Complete User Service

```typescript
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable } from 'rxjs';

export interface User {
  id: number;
  name: string;
  email: string;
  isActive: boolean;
}

@Injectable({
  providedIn: 'root'
})
export class UserService {
  
  // Private data storage
  private users: User[] = [
    { id: 1, name: 'John Doe', email: 'john@example.com', isActive: true },
    { id: 2, name: 'Jane Smith', email: 'jane@example.com', isActive: false }
  ];
  
  // BehaviorSubject to share data with components
  private usersSubject = new BehaviorSubject<User[]>(this.users);
  
  constructor() { 
    console.log('UserService initialized');
  }
  
  // Get all users as Observable (reactive data stream)
  getUsers(): Observable<User[]> {
    return this.usersSubject.asObservable();
  }
  
  // Get a single user by ID
  getUserById(id: number): User | undefined {
    return this.users.find(user => user.id === id);
  }
  
  // Add a new user
  addUser(user: Omit<User, 'id'>): void {
    const newUser: User = {
      id: this.generateId(),
      ...user
    };
    
    this.users.push(newUser);
    this.usersSubject.next([...this.users]);  // Notify subscribers
  }
  
  // Update an existing user
  updateUser(id: number, updatedUser: Partial<User>): boolean {
    const userIndex = this.users.findIndex(user => user.id === id);
    
    if (userIndex !== -1) {
      this.users[userIndex] = { ...this.users[userIndex], ...updatedUser };
      this.usersSubject.next([...this.users]);
      return true;
    }
    
    return false;
  }
  
  // Delete a user
  deleteUser(id: number): boolean {
    const userIndex = this.users.findIndex(user => user.id === id);
    
    if (userIndex !== -1) {
      this.users.splice(userIndex, 1);
      this.usersSubject.next([...this.users]);
      return true;
    }
    
    return false;
  }
  
  // Toggle user active status
  toggleUserStatus(id: number): boolean {
    const user = this.getUserById(id);
    if (user) {
      return this.updateUser(id, { isActive: !user.isActive });
    }
    return false;
  }
  
  // Get active users only
  getActiveUsers(): User[] {
    return this.users.filter(user => user.isActive);
  }
  
  // Private helper method
  private generateId(): number {
    return Math.max(...this.users.map(user => user.id), 0) + 1;
  }
}
```

### Using Services in Components

**Dependency Injection**: Angular automatically provides service instances to components that need them.

```typescript
import { Component, OnInit, OnDestroy } from '@angular/core';
import { Subscription } from 'rxjs';
import { UserService, User } from '../services/user.service';

@Component({
  selector: 'app-user-list',
  template: `
    <div>
      <h2>User Management</h2>
      
      <!-- Add new user form -->
      <div class="add-user-form">
        <input [(ngModel)]="newUserName" placeholder="Name">
        <input [(ngModel)]="newUserEmail" placeholder="Email">
        <button (click)="addUser()">Add User</button>
      </div>
      
      <!-- Users list -->
      <div *ngFor="let user of users" class="user-card">
        <h3>{{user.name}}</h3>
        <p>{{user.email}}</p>
        <p>Status: {{user.isActive ? 'Active' : 'Inactive'}}</p>
        
        <button (click)="toggleStatus(user.id)">
          {{user.isActive ? 'Deactivate' : 'Activate'}}
        </button>
        <button (click)="deleteUser(user.id)">Delete</button>
      </div>
    </div>
  `
})
export class UserListComponent implements OnInit, OnDestroy {
  
  users: User[] = [];
  newUserName: string = '';
  newUserEmail: string = '';
  private subscription: Subscription = new Subscription();
  
  // Inject the service through the constructor
  constructor(private userService: UserService) {}
  
  ngOnInit(): void {
    // Subscribe to user data changes
    this.subscription.add(
      this.userService.getUsers().subscribe(users => {
        this.users = users;
        console.log('Users updated:', users);
      })
    );
  }
  
  ngOnDestroy(): void {
    // Clean up subscriptions to prevent memory leaks
    this.subscription.unsubscribe();
  }
  
  addUser(): void {
    if (this.newUserName && this.newUserEmail) {
      this.userService.addUser({
        name: this.newUserName,
        email: this.newUserEmail,
        isActive: true
      });
      
      // Clear form
      this.newUserName = '';
      this.newUserEmail = '';
    }
  }
  
  toggleStatus(userId: number): void {
    this.userService.toggleUserStatus(userId);
  }
  
  deleteUser(userId: number): void {
    if (confirm('Are you sure you want to delete this user?')) {
      this.userService.deleteUser(userId);
    }
  }
}
```

### Service Communication Between Components

Services can act as communication bridges between components that don't have a direct parent-child relationship.

**Notification Service Example**:
```typescript
import { Injectable } from '@angular/core';
import { Subject, Observable } from 'rxjs';

export interface Notification {
  message: string;
  type: 'success' | 'error' | 'warning' | 'info';
  timestamp: Date;
}

@Injectable({
  providedIn: 'root'
})
export class NotificationService {
  
  private notificationSubject = new Subject<Notification>();
  
  // Observable that components can subscribe to
  notifications$ = this.notificationSubject.asObservable();
  
  // Methods to send different types of notifications
  success(message: string): void {
    this.sendNotification(message, 'success');
  }
  
  error(message: string): void {
    this.sendNotification(message, 'error');
  }
  
  warning(message: string): void {
    this.sendNotification(message, 'warning');
  }
  
  info(message: string): void {
    this.sendNotification(message, 'info');
  }
  
  private sendNotification(message: string, type: Notification['type']): void {
    const notification: Notification = {
      message,
      type,
      timestamp: new Date()
    };
    
    this.notificationSubject.next(notification);
  }
}
```

**Using the Notification Service**:
```typescript
// Any component can now send notifications
export class SomeComponent {
  constructor(private notificationService: NotificationService) {}
  
  saveData(): void {
    // Simulate saving data
    setTimeout(() => {
      this.notificationService.success('Data saved successfully!');
    }, 1000);
  }
  
  handleError(): void {
    this.notificationService.error('Something went wrong!');
  }
}

// Notification display component
export class NotificationComponent implements OnInit {
  notifications: Notification[] = [];
  
  constructor(private notificationService: NotificationService) {}
  
  ngOnInit(): void {
    this.notificationService.notifications$.subscribe(notification => {
      this.notifications.push(notification);
      
      // Auto-remove after 5 seconds
      setTimeout(() => {
        this.removeNotification(notification);
      }, 5000);
    });
  }
  
  removeNotification(notification: Notification): void {
    const index = this.notifications.indexOf(notification);
    if (index > -1) {
      this.notifications.splice(index, 1);
    }
  }
}
```

---

## HTTP Client

The HTTP Client is Angular's way of communicating with backend servers and APIs. Think of it as a messenger that carries requests to servers and brings back responses.

### Setting Up HTTP Client

**app.module.ts**:
```typescript
import { HttpClientModule } from '@angular/common/http';

@NgModule({
  imports: [
    BrowserModule,
    HttpClientModule,  // Add this to imports
    // ... other imports
  ],
  // ... rest of module configuration
})
export class AppModule { }
```

### Creating an HTTP Service

Let's create a service that handles API communication:

**api.service.ts**:
```typescript
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders, HttpErrorResponse, HttpParams } from '@angular/common/http';
import { Observable, throwError } from 'rxjs';
import { catchError, map, retry } from 'rxjs/operators';

export interface Post {
  id: number;
  title: string;
  body: string;
  userId: number;
}

@Injectable({
  providedIn: 'root'
})
export class ApiService {
  
  private baseUrl = 'https://jsonplaceholder.typicode.com';
  
  // HTTP headers for requests
  private httpOptions = {
    headers: new HttpHeaders({
      'Content-Type': 'application/json'
    })
  };
  
  constructor(private http: HttpClient) {}
  
  // GET request - Fetch all posts
  getPosts(): Observable<Post[]> {
    return this.http.get<Post[]>(`${this.baseUrl}/posts`)
      .pipe(
        retry(3),  // Retry failed requests up to 3 times
        catchError(this.handleError)  // Handle errors
      );
  }
  
  // GET request with parameters - Fetch posts by user ID
  getPostsByUser(userId: number): Observable<Post[]> {
    const params = new HttpParams().set('userId', userId.toString());
    
    return this.http.get<Post[]>(`${this.baseUrl}/posts`, { params })
      .pipe(
        catchError(this.handleError)
      );
  }
  
  // GET request - Fetch single post by ID
  getPost(id: number): Observable<Post> {
    return this.http.get<Post>(`${this.baseUrl}/posts/${id}`)
      .pipe(
        catchError(this.handleError)
      );
  }
  
  // POST request - Create new post
  createPost(post: Omit<Post, 'id'>): Observable<Post> {
    return this.http.post<Post>(`${this.baseUrl}/posts`, post, this.httpOptions)
      .pipe(
        catchError(this.handleError)
      );
  }
  
  // PUT request - Update entire post
  updatePost(post: Post): Observable<Post> {
    return this.http.put<Post>(`${this.baseUrl}/posts/${post.id}`, post, this.httpOptions)
      .pipe(
        catchError(this.handleError)
      );
  }
  
  // PATCH request - Partially update post
  patchPost(id: number, changes: Partial<Post>): Observable<Post> {
    return this.http.patch<Post>(`${this.baseUrl}/posts/${id}`, changes, this.httpOptions)
      .pipe(
        catchError(this.handleError)
      );
  }
  
  // DELETE request - Delete post
  deletePost(id: number): Observable<{}> {
    return this.http.delete(`${this.baseUrl}/posts/${id}`)
      .pipe(
        catchError(this.handleError)
      );
  }
  
  // Search posts (with query parameters)
  searchPosts(query: string): Observable<Post[]> {
    const params = new HttpParams().set('q', query);
    
    return this.http.get<Post[]>(`${this.baseUrl}/posts`, { params })
      .pipe(
        map(posts => posts.filter(post => 
          post.title.toLowerCase().includes(query.toLowerCase()) ||
          post.body.toLowerCase().includes(query.toLowerCase())
        )),
        catchError(this.handleError)
      );
  }
  
  // Error handling method
  private handleError(error: HttpErrorResponse): Observable<never> {
    let errorMessage = 'An unknown error occurred';
    
    if (error.error instanceof ErrorEvent) {
      // Client-side error
      errorMessage = `Client Error: ${error.error.message}`;
    } else {
      // Server-side error
      errorMessage = `Server Error Code: ${error.status}\nMessage: ${error.message}`;
    }
    
    console.error('HTTP Error:', errorMessage);
    return throwError(errorMessage);
  }
  
  // Upload file (bonus method)
  uploadFile(file: File): Observable<any> {
    const formData = new FormData();
    formData.append('file', file);
    
    // Note: Remove Content-Type header for file uploads (browser sets it automatically)
    return this.http.post(`${this.baseUrl}/upload`, formData)
      .pipe(
        catchError(this.handleError)
      );
  }
}
```

### Using HTTP Service in Components

```typescript
import { Component, OnInit, OnDestroy } from '@angular/core';
import { Subscription } from 'rxjs';
import { ApiService, Post } from '../services/api.service';

@Component({
  selector: 'app-posts',
  template: `
    <div>
      <h2>Posts Management</h2>
      
      <!-- Loading indicator -->
      <div *ngIf="loading" class="loading">
        Loading posts...
      </div>
      
      <!-- Error message -->
      <div *ngIf="errorMessage" class="error">
        {{errorMessage}}
      </div>
      
      <!-- Search -->
      <div class="search-section">
        <input [(ngModel)]="searchQuery" placeholder="Search posts...">
        <button (click)="searchPosts()">Search</button>
        <button (click)="loadAllPosts()">Show All</button>
      </div>
      
      <!-- Add new post form -->
      <div class="add-post-form">
        <h3>Add New Post</h3>
        <input [(ngModel)]="newPost.title" placeholder="Title">
        <textarea [(ngModel)]="newPost.body" placeholder="Content"></textarea>
        <input [(ngModel)]="newPost.userId" type="number" placeholder="User ID">
        <button (click)="addPost()" [disabled]="loading">Add Post</button>
      </div>
      
      <!-- Posts list -->
      <div class="posts-container">
        <div *ngFor="let post of posts" class="post-card">
          <h3>{{post.title}}</h3>
          <p>{{post.body}}</p>
          <small>User ID: {{post.userId}} | Post ID: {{post.id}}</small>
          
          <div class="post-actions">
            <button (click)="editPost(post)">Edit</button>
            <button (click)="deletePost(post.id)">Delete</button>
          </div>
        </div>
      </div>
    </div>
  `,
  styles: [`
    .loading { color: blue; }
    .error { color: red; background: #ffebee; padding: 10px; margin: 10px 0; }
    .post-card { border: 1px solid #ddd; padding: 15px; margin: 10px 0; }
    .post-actions { margin-top: 10px; }
    .post-actions button { margin-right: 10px; }
    .add-post-form { background: #f5f5f5; padding: 20px; margin: 20px 0; }
    .add-post-form input, .add-post-form textarea { 
      width: 100%; margin: 5px 0; padding: 8px; 
    }
  `]
})
export class PostsComponent implements OnInit, OnDestroy {
  
  posts: Post[] = [];
  loading: boolean = false;
  errorMessage: string = '';
  searchQuery: string = '';
  
  newPost: Omit<Post, 'id'> = {
    title: '',
    body: '',
    userId: 1
  };
  
  private subscriptions = new Subscription();
  
  constructor(private apiService: ApiService) {}
  
  ngOnInit(): void {
    this.loadAllPosts();
  }
  
  ngOnDestroy(): void {
    this.subscriptions.unsubscribe();
  }
  
  loadAllPosts(): void {
    this.loading = true;
    this.errorMessage = '';
    
    this.subscriptions.add(
      this.apiService.getPosts().subscribe({
        next: (posts) => {
          this.posts = posts;
          this.loading = false;
          console.log('Posts loaded:', posts.length);
        },
        error: (error) => {
          this.errorMessage = error;
          this.loading = false;
          console.error('Error loading posts:', error);
        }
      })
    );
  }
  
  searchPosts(): void {
    if (!this.searchQuery.trim()) {
      this.loadAllPosts();
      return;
    }
    
    this.loading = true;
    this.errorMessage = '';
    
    this.subscriptions.add(
      this.apiService.searchPosts(this.searchQuery).subscribe({
        next: (posts) => {
          this.posts = posts;
          this.loading = false;
        },
        error: (error) => {
          this.errorMessage = error;
          this.loading = false;
        }
      })
    );
  }
  
  addPost(): void {
    if (!this.newPost.title || !this.newPost.body) {
      this.errorMessage = 'Please fill in title and content';
      return;
    }
    
    this.loading = true;
    this.errorMessage = '';
    
    this.subscriptions.add(
      this.apiService.createPost(this.newPost).subscribe({
        next: (createdPost) => {
          this.posts.unshift(createdPost);  // Add to beginning of list
          this.resetNewPostForm();
          this.loading = false;
          console.log('Post created:', createdPost);
        },
        error: (error) => {
          this.errorMessage = error;
          this.loading = false;
        }
      })
    );
  }
  
  editPost(post: Post): void {
    const updatedTitle = prompt('Edit title:', post.title);
    if (updatedTitle && updatedTitle !== post.title) {
      this.subscriptions.add(
        this.apiService.patchPost(post.id, { title: updatedTitle }).subscribe({
          next: (updatedPost) => {
            const index = this.posts.findIndex(p => p.id === post.id);
            if (index !== -1) {
              this.posts[index] = updatedPost;
            }
            console.log('Post updated:', updatedPost);
          },
          error: (error) => {
            this.errorMessage = error;
          }
        })
      );
    }
  }
  
  deletePost(postId: number): void {
    if (confirm('Are you sure you want to delete this post?')) {
      this.subscriptions.add(
        this.apiService.deletePost(postId).subscribe({
          next: () => {
            this.posts = this.posts.filter(post => post.id !== postId);
            console.log('Post deleted:', postId);
          },
          error: (error) => {
            this.errorMessage = error;
          }
        })
      );
    }
  }
  
  private resetNewPostForm(): void {
    this.newPost = {
      title: '',
      body: '',
      userId: 1
    };
  }
}
```

### HTTP Interceptors

Interceptors allow you to modify HTTP requests and responses globally. They're like middleware that sits between your app and the server.

**auth.interceptor.ts**:
```typescript
import { Injectable } from '@angular/core';
import { HttpInterceptor, HttpRequest, HttpHandler, HttpEvent } from '@angular/common/http';
import { Observable } from 'rxjs';
import { finalize } from 'rxjs/operators';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  
  private activeRequests = 0;
  
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    
    // Show loading indicator
    this.activeRequests++;
    this.showLoading();
    
    // Add authentication token to request
    const authToken = localStorage.getItem('authToken');
    
    if (authToken) {
      const authReq = req.clone({
        headers: req.headers.set('Authorization', `Bearer ${authToken}`)
      });
      
      return next.handle(authReq).pipe(
        finalize(() => {
          this.activeRequests--;
          if (this.activeRequests === 0) {
            this.hideLoading();
          }
        })
      );
    }
    
    return next.handle(req).pipe(
      finalize(() => {
        this.activeRequests--;
        if (this.activeRequests === 0) {
          this.hideLoading();
        }
      })
    );
  }
  
  private showLoading(): void {
    // Show global loading indicator
    document.body.classList.add('loading');
  }
  
  private hideLoading(): void {
    // Hide global loading indicator
    document.body.classList.remove('loading');
  }
}
```

**Register the Interceptor in app.module.ts**:
```typescript
import { HTTP_INTERCEPTORS } from '@angular/common/http';
import { AuthInterceptor } from './interceptors/auth.interceptor';

@NgModule({
  providers: [
    {
      provide: HTTP_INTERCEPTORS,
      useClass: AuthInterceptor,
      multi: true
    }
  ],
})
export class AppModule { }
```

---

## Summary and Next Steps

Congratulations! You now have a comprehensive understanding of Angular from basic setup to advanced concepts. Here's what you've learned:

### Core Concepts Mastered:
- **Environment Setup**: How to prepare your development environment
- **Project Creation**: Building Angular applications from scratch
- **Components**: The building blocks of Angular applications
- **Communication**: How components talk to each other
- **Services**: Sharing logic and data across your application
- **Routing**: Navigation between different views
- **HTTP Client**: Communicating with backend APIs
- **Event Handling**: Making your applications interactive

### Best Practices to Remember:
1. **Always unsubscribe** from Observables to prevent memory leaks
2. **Use services** for data management and business logic
3. **Keep components focused** on UI concerns
4. **Follow naming conventions** (kebab-case for selectors, camelCase for properties)
5. **Handle errors gracefully** in HTTP requests
6. **Use TypeScript features** like interfaces and type safety

### What to Practice Next:
1. Build a complete application combining all these concepts
2. Learn about Angular Forms (reactive forms and template-driven forms)
3. Explore Angular Material for UI components
4. Study state management with NgRx for complex applications
5. Learn about Angular testing (unit tests and e2e tests)
6. Explore Progressive Web App (PWA) features

### Resources for Continued Learning:
- **Official Angular Documentation**: [angular.io](https://angular.io)
- **Angular CLI Reference**: Learn all available commands
- **RxJS Documentation**: Master reactive programming
- **TypeScript Handbook**: Deepen your TypeScript knowledge

Remember: The best way to learn Angular is by building real projects. Start with simple applications and gradually add more complex features as you become comfortable with each concept.

Happy coding! 🚀
