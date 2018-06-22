# Contents

1. Setting up your Hadron Code

2. Implementation in groovy

3. Advanced Usage

## 1. Setting up your Hadron Code
While the logic is similar in writing the code for electron PID, there are some differences to be aware of. The main difference is that instead of return a map structure with the entry set representing the index of the particle and value as a boolean, the `MLEParticleFinder` class returns a CoatJava `Particle` object. `Particle` is a class that contains methods to retrieve member variables such as the PID (in this case 2212, 321, and 211 ), likelihood, and confidence level value (ranges between 0 to 1 ). The user can then access these value to make informed hadron particle identification as illustrated in the next section.

## 2. Implementation in groovy



