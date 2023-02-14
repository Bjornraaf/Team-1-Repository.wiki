# Class Organization
Classes should be organized with the reader in mind rather than the writer. Since most readers will be using the public interface of the class.<br><br>
Source files should contain only one public type, although multiple internal classes are allowed.
<br><br>

Source files should be given the name of the public class in the file.<br><br>
Organize namespaces with a clearly defined structure,<br><br>
Class members should be alphabetized, and grouped into sections:
* Constant Fields
* Static Fields
* Fields
* Constructors
* Properties
* Events / Delegates
* LifeCycle Methods (Awake, OnEnable, OnDisable, OnDestroy)
* Public Methods
* Private Methods
## Nested types
Within each of these groups order by access:
* public
* serializedFields
* internal
* protected
* private<br>

The only exception is serialized or public UnityEvent which should always be declared under everything else. this is to make the inspector more organized.
```namespace ProjectName
{
	/// <summary>  
	/// Brief summary of what the class does
	/// </summary>
    public class Account
    {
      [Tooltip("Public variables set in the Inspector, should have a Tooltip")]
      public static string BankName;
      
	  /// <summary>  
	  /// They should also have a summary
	  /// </summary>
      public static decimal Reserves;
 
      public string BankName;
      public const string ShippingType = "DropShip";
      
      private float _timeToDie;
      
      // UnityEvents should always be defined last. this is to make the editor look more readable.
      public UnityEvent onOpened = new();
      public UnityEvent onClosed = new();
	 
      public string Number {get; set;}
      public DateTime DateOpened {get; set;}
      public DateTime DateClosed {get; set;}
      public decimal Balance {get; set;}
            
      public Awake()
      {
        // ...
      }
      
      #endregion
	  #region Public Methods
	  
      public AddObjectToBank()
      {
        // ...
      }
    }
}
```
## Namespace
Use a namespace to ensure your scoping of classes/enum/interface/etc won't conflict with existing ones from other namespaces or the global namespace. The project should at minimum use the projects name for the Namespace to prevent conflicts with any imported Third Party assets.

## All Public Functions Should Have A Summary
Simply, any function that has an access modifier of Public should have its summary filled out.
```/// <summary>
/// Fire a gun
/// </summary>
public void Fire()
{
// Fire the gun.
}
```

## Commenting
Comments should be used to describe intention, algorithmic overview, and/or logical flow. It would be ideal if from reading the comments alone someone other than the author could understand a function’s intended behavior and general operation.<br><br>

While there are no minimum comment requirements and certainly some very small routines need no commenting at all, it is hoped that most routines will have comments reflecting the programmer’s intent and approach.

## Comment style
Place the comment on a separate line, not at the end of a line of code.<br><br>

Begin comment text with an uppercase letter.<br><br>

End comment text with a period.<br><br>

Insert one space between the comment delimiter (//) and the comment text, as shown in the following example.<br><br>

The // (two slashes) style of comment tags should be used in most situations. Where ever possible, place comments above the code instead of beside it. Here are some examples:  
        ```// Sample comment above a variable.
        private int _myInt = 5;```

## Spacing
* Do use a single space after a comma between function arguments.
Example: Console.In.Read(myChar, 0, 1);
* Do not use a space after the parenthesis and function arguments.
* Do not use spaces between a function name and parenthesis.
* Do not use spaces inside brackets.

# Naming Conventions
## Functions
This section describes how you should author functions, events, and event dispatchers. Everything that applies to functions also applies to events, unless otherwise noted.<br<br>

## Function Naming
The naming of functions, events, and event dispatchers is critically important. Based on the name alone, certain assumptions can be made about functions. For example:
* Is it a pure function?
* Is it fetching state information?
* Is it a handler?
* What is its purpose?
<br><br>

These questions and more can all be answered when functions are named appropriately.
<br><br>

All Functions Should Be Verbs All functions and events perform some form of action, whether its getting info, calculating data, or causing something to explode. Therefore, all functions should start with verbs. They should be worded in the present tense whenever possible. They should also have some context as to what they are doing.
Good examples:
* Fire - Good example if in a Character / Weapon class, as it has context. Bad if in a Barrel / Grass / any ambiguous class.
* Jump - Good example if in a Character class, otherwise, needs context.
* Explode
* ReceiveMessage
* SortPlayerArray
* GetArmOffset
* GetCoordinates
* UpdateTransforms
* EnableBigHeadMode
* IsEnemy - "Is" is a verb.
### Bad examples:
* Dead - Is Dead? Will deaden?
* Rock
* ProcessData - Ambiguous, these words mean nothing.
* PlayerState - Nouns are ambiguous.
* Color - Verb with no context, or ambiguous noun.

## Functions Returning Bool Should Ask Questions
When writing a function that does not change the state of or modify any object and is purely for getting information, state, or computing a yes/no value, it should ask a question. This should also follow the verb rule.
<br><br>

This is extremely important as if a question is not asked, it may be assumed that the function performs an action and is returning whether that action succeeded.
### Good examples:
* IsDead
* IsOnFire
* IsAlive
* IsSpeaking
* IsHavingAnExistentialCrisis
* IsVisible
* HasWeapon - "Has" is a verb.
* WasCharging - "Was" is past-tense of "be". Use "was" when referring to 'previous frame' or 'previous state'.
* CanReload - "Can" is a verb.
### Bad examples:
* Fire - Is on fire? Will fire? Do fire?
* OnFire - Can be confused with event dispatcher for firing.
* Dead - Is dead? Will deaden?
* Visibility - Is visible? Set visibility? A description of flying conditions?
* Event Handlers and Dispatchers Should Start With On
* Any function that handles an event or dispatches an event should start with On and continue to follow the verb rule.
### Good examples:
* OnDeath - Common collocation in games
* OnPickup
* OnReceiveMessage
* OnMessageRecieved
* OnTargetChanged
* OnClick
* OnLeave Bad examples:
* OnData
* OnTarget