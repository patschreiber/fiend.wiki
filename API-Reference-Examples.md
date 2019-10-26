## Components

### Component list is empty
```ts
this.Player = new Player({x:125,y:125});
console.log('this.Player.listComponents() :', this.Player.listComponents());
```
Output:
```
this.Player.listComponents() : []
```

### Getting a handle on an attached Component
```ts
this.Player.addComponent(new MovementComponent());
let comp = this.Player.getComponent("MovementComponent");
console.log('comp :', comp);
```
Output:
```
comp : MovementComponent {typeId: "MovementComponent", speed: 100}
```

### Removing a Component
```ts
this.Player.removeComponent("LifeforceComponent");
this.Player.removeComponent("LifeforceComponent");
```
Output: 
```
removeComponentError : Cannot remove Component LifeforceComponent since one's not attached to this GameActor(id:1)
```

### Listing attached Components
```ts
this.Player.addComponent(new LifeforceComponent());
this.Player.addComponent(new MovementComponent());
console.log('this.Player.listComponents() :', this.Player.listComponents());
```
Output: 
```
this.Player.listComponents() : ["MovementComponent"]
```