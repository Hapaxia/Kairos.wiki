# Introduction
Class to simplify and generalise timestep control.

# Usage
The basic usage of this class is similar in concept to [[Timestep Lite]]. It may help to first read that page.

Basic usage:
 1. declare `Timestep`,
 2. call `Timestep::addFrame()` each frame,
 3. perform your updates in a while loop using the condition: `Timestep::isUpdateRequired()`.

In code (steps above marked in comments):
```c++
kairos::Timestep timestep; // (1)
while (inMainLoop)
{
    processEvents();

    timestep.addFrame(); // (2)
    while (timestep.isUpdateRequired()) // (3)
    {
        performUpdates(timestep.getStep()); // updates should be multiplied by this step (commonly known as "delta time" or "dt")
    }

    renderFrame();
}
```

# Simple Example
This example works identically to the [[Timestep Lite]] simple example but does not require a separate clock to be manually handled and the `static_cast` in the [[Timestep Lite]] version is no longer necessary.  
The actual usage of Timestep is the three points listed above and are clearly marked in this example in comments.
```c++
#include <SFML/Graphics.hpp>
#include <Kairos/Timestep.hpp>
int main()
{
    sf::RenderWindow window(sf::VideoMode(600, 400), "Kairos - Timestep");
    kairos::Timestep timestep; // (1)
    const float dt{ timestep.getStepAsFloat() }; // Timestep can return the step as a float instead of its usual double, which can avoid manual casting
    const float movementSpeed{ 250.f };
    sf::CircleShape circle(50.f);
    circle.setOrigin(circle.getRadius(), circle.getRadius());
    circle.setPosition(sf::Vector2f(window.getSize() / 2u));
    while (window.isOpen())
    {
        sf::Event event;
        while (window.pollEvent(event))
        {
            if (event.type == sf::Event::Closed)
                window.close();
        }
        timestep.addFrame(); // (2)
        while (timestep.isUpdateRequired()) // (3)
        {
            if (sf::Keyboard::isKeyPressed(sf::Keyboard::Up))
                circle.move(0.f, -movementSpeed * dt);
            if (sf::Keyboard::isKeyPressed(sf::Keyboard::Down))
                circle.move(0.f, movementSpeed * dt);
            if (sf::Keyboard::isKeyPressed(sf::Keyboard::Left))
                circle.move(-movementSpeed * dt, 0.f);
            if (sf::Keyboard::isKeyPressed(sf::Keyboard::Right))
                circle.move(movementSpeed * dt, 0.f);
            if (circle.getPosition().x < circle.getRadius())
                circle.setPosition(circle.getRadius(), circle.getPosition().y);
            else if (circle.getPosition().x > window.getSize().x - circle.getRadius())
                circle.setPosition(window.getSize().x - circle.getRadius(), circle.getPosition().y);
            if (circle.getPosition().y < circle.getRadius())
                circle.setPosition(circle.getPosition().x, circle.getRadius());
            else if (circle.getPosition().y > window.getSize().y - circle.getRadius())
                circle.setPosition(circle.getPosition().x, window.getSize().y - circle.getRadius());
        }
        window.clear();
        window.draw(circle);
        window.display();
    }
    return EXIT_SUCCESS;
}
```
This example requires the [SFML] library.

# Details
Timestep uses type double for all input parameters and returns type double as standard. To explicitly return type float, a specific method - with AsFloat appended to its name - must be used.

- **`setStep(double)`**  
takes the size (in seconds) of the required timestep. This can be negative.

- **`getStep()`**  
returns the step (as a double).

- **`getStepAsFloat()`**  
returns the step as a float.

- **`resetTime()`**  
sets the internal clock and overall time to zero.

- **`isUpdateRequired()`**  
returns a bool that is true if enough time has passed to process a full step.

- **`getInterpolationAlpha()`**  
returns - as a double - the alpha (0 - 1) of the position in time between the current step and the next one. This is often used to interpolate states.

- **`getInterpolationAlphaAsFloat()`**  
returns the interpolation alpha as a float instead of a double.

- **`addFrame()`**  
used to add a frame to Timestep. This should be called once per frame, every frame.

- **`getOverall()`**  
returns the current overall time in seconds as a double. This is update per timestep so, for example, if your time-step is static, this time would be in multiples of the timestep.

- **`getOverallAsFloat()`**  
return the current overall time in seconds as a float.

- **`getTime()`**  
returns the current passed time in seconds as a double. It is not necessarily real-time. Timestep's internal time can have its speed changed and `getOverall()` returns the internal time.

- **`getTimeAsFloat()`**  
returns the current passed time in seconds as a float.

- **`setMaxAccumulation(double)`**  
allows you to provide a maximum amount of time for Timestep to accumulate before ignoring any further time passing.

- **`setTimeSpeed(double)`**  
takes a double representing the ratio of Timestep's internal clock to real-time. Negative values are allowed.

- **`getTimeSpeed()`**  
returns the current speed of Timestep's internal time as a double. May be negative.

- **`pause()`**  
pauses Timestep. That is, it pauses its internal clock.

- **`unpause()`**  
unpauses Timestep. That is, it resumes its internal clock.

- **`isPaused()`**  
returns a bool that is true if Timestep is currently paused.

# Example
[Timestep example] - this is a similar example to the simple example above but using more features.




[Timestep example]: https://github.com/Hapaxia/Kairos/blob/master/examples/timeStepExample.cpp
[SFML]: http://www.sfml-dev.org/