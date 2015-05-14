# What is JRune?
JRune is a game engine for Java games. It is created to be used for the creation of role-playing games but as it is a very basic engine it may be used for more than that. In its current state (0.0.1 alpha) it can be used to create games that are based on two-dimensional maps with a Cartesian coordinate system as their backbone.  

## No Visual Output - I am blind!
A special characteristic of this engine is that it is agnostic of any visual output layer. So what does this mean? It means that, unlike other game engines, it does not include any specifics for any kind of output layer like 2D- or 3D-graphics. This means that you have to provide this one yourself when you intend to use JRune as the backbone of your game. Some people may see this as a downside of the engine but it is actually intended to be a feature as the development thus does focus on providing neat and easy to use interfaces for the rest of the engine (like HTTP and networking support). So you are not bound to any specific visual output like specific libraries or ways to display your game.

## The Idea at the Beginning
In the beginning JRune was started to be the central nervous system of ROUGE- and MUD-like, text-based games. This is how you will see it to be used in the tutorial game application. As the idea started as a C++ project it pretty soon turned out that the ideas that existed for this engine were far greater than a simple text-adventure engine and thereby the decision was made to move it to Java and remove any visual output layer.

## Core Focus
In its basic functionality JRune focuses to provide an engine for role-playing games of any kind. You may still use it to implement other games, but all design decisions and implementations will be made with the idea of an RPG driving it.

# Subsystem Overview
The engine provides multiple areas of functionality that are divided into different subsystems. Those do work together to provide you a fully functional game engine. To get more information about the different aspects see their documentation pages.

The following subsystems are provided by release 0.0.1 (alpha).

## Entity Management
Every object that appears in your game is represented as an entity within the engine. These entities may be characters like monsters the player has to defeat or objects he or she can use. Every game object is based on multiple properties that define it. The engine lets you manage the creation, instantiation and modification of these entities.

## Scripting
The engine lets you implement specific intelligence and actions of entities by using Lua. This way you can either create your own code to make entities act and interact or use the built-in scripting. It allows you to create intelligent entities with actions and reactions. Scripts can also be used in other areas like describing the game loop or customising maps.

## Map Management
Entities on their own are quite useful but a bit dull. You can place entities on different maps, move them around and use stuff like built-in collision detection and path-finding. Currently only two-dimensional maps are supported. Further releases are planned to be able to handle a third dimension too.