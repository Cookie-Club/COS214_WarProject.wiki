# Functional requirements
1. Users can select either design mode or real mode. 
2. The user can choose the number of troops for both sides and size of map
3. The system will set up the world map placing the user’s troops and enemy troops 
4. In Real mode the simulation will run until one side is victorious 
5. In Design mode the user can pause the simulation and change the number of troops on either or both sides. 
6. The system will allocate resources
7. The system will simulate battles between the opposing sides
8. The system will decide a winner based on each sides morality score and number of resources 

# Decided Design Patterns 
1. Prototype- Specify the kinds of militaryUnit objects to create using a prototypical instance, and create new objects by cloning this prototype. Make copies of existing Military unit objects 
Prototype: MilitaryUnit
concretePrototype: Team (Infantry,Tank), Squad
2. Memento-  Capture and externalise an The War’s internal state so that the current War can be saved and restored to this state later when the war resumes. 
Originator: War 
Memento: SaveState
Caretaker: Caretaker

3. Template Method- Define the skeleton of the retreat algorithm in participants, deferring some steps to subclasses: central powers and alliedpowers.
AbstractClass: Participants
ConcreteClass: CentralPowers, Alliedpowers

4. State (1)- Allow the cell object to alter its behaviour when its internal state changes from alliedOwned, AxisOwned, Empty or WarScene. The object will appear to change its class. 
State: CellState
ConcreteState: alliedOwned, AxisOwned, Empty, WarScene
Context: Cell

State (2)-  Allow participants to alter their behaviour when its internal state changes from Aggresive and defensive.  
State: Action
concreteState: Aggressive, Defensive
Context: participants 

5. Strategy- Defne a family of execute algorithms and place them in different classes and make their objects interchangeable
Strategy: moveStrategy
ConcreteStrategy: infiltrate, frontline
Context: Context

6. Abstract Factory- Produces families of related of related teamMembers, without specifying concrete classes 
AbstractFactory: Factory 
ConcreteFactory: Alliedfactory, AxisFactory
AbstractProduct: Infantry, Tank
ConcreteProduct: AlliedInfantry, AxisInfantry, AlliedTank, AxisTank

7. Composite - Provides the basic structure of an army with individual military personnel being a part of a Squad
Component:militaryUnit
Leaf: TeamMembers
Composite: Squad

8. Decorator - Sets the specific attributes of a cell. These attributes decides what benefits the cell provides to the Squad that currently resides on the specific cell. This pattern also forms part of the Factory Method which is discussed further on.
Component: Cell
ConcreteComponent: bog, flatlands
Decorator: CellFeatures
ConcreteDecorator: AmmoDeposit, FuelDeposit

9. Factory method- provides an interface for creating resource objects in a superclass, but allows subclasses to alter the type of resources that will be created. 
Product: CellFeatures
ConcreteProduct: AmmoDeposit, FuelDeposit
Creator: FeatureFactory
ConcreteCreator: AmmoDepoFactory, FuelDepoFactory

10. Command -  Turns a request into a stand-alone object that contains all information about the request. 
Command: Order
ConcreteCommand: Bombardment
Invoker: MilitaryUnit
Reciever: Cell

 
11. Chain of responsibility-  Lets you pass bombardment requests along a chain of handlers. Upon receiving a request, each handler decides either to process the request or to pass it to the next handler in the chain.
Handler: Bombardment
ConcreteHandler: InfantryDamage



# Visual paradigm project
-can be found [here](https://drive.google.com/file/d/157gHAqmQo1Fjgd_CTNIZUk66O-8lX1ld/view?usp=share_link).


**link to pdf of vpp

*link to diagrams per question

2.1 Identify the functional requirements.\
2.2 Design the processes using Activity diagrams.\
2.3 Decide on the patterns to address the functionality defined by the functional requirements and processes.\
2.4 Design the classes for each of the identified patterns taking their interrelationships into account.\
2.5 Draw a class diagram of your system.\
2.6 Draw Sequence and communication diagrams showing the message passing between objects.\
2.7 Design state diagrams showing how an object (which could also be a composite) changes state.\
2.8 Provide at least two object diagrams showing the state of the objects active in the war simulation at a
specific point in time