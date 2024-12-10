# Refactoring Solutions: Applying the Single Responsibility Principle (SRP) to a Blackjack Game

This document provides solutions to the SRP refactoring exercise for the Blackjack game. It includes specific implementations and explanations for improving the codebase by separating responsibilities into distinct classes and utilities.

---

## Refactoring the `Human` Class

### Problem
The `Human` class mixes responsibilities:
- Managing the player’s hand of cards.
- Implementing game-specific logic, such as dynamically adjusting the value of an Ace.

### Solution
Separate the game logic into a utility class `CardRules` while keeping `Human` focused on managing cards.

#### Refactored Code
```cpp
// CardRules.hpp
class CardRules {
public:
    static int getCardValue(const Card& card, int currentSum);
};

// CardRules.cpp
int CardRules::getCardValue(const Card& card, int currentSum) {
    if (card.getNumber() > 10) return 10;  // Face cards
    if (card.getNumber() == 1) return (currentSum + 11 > 21) ? 1 : 11;  // Ace
    return card.getNumber();
}

// Human.cpp (Modified)
void Human::addCard(Card c) {
    hand.push_back(c);
    sum += CardRules::getCardValue(c, sum);
}
```

# Benefits
* The Human class now focuses on managing the hand and delegating game-specific logic to CardRules.
* Easier to modify rules for Ace handling or card values without affecting Human.


## Refactoring the Deck Class

### Problem
The Deck class manages both:

* Deck initialization.
* Shuffling logic.

Solution
Introduce a Shuffler utility class to handle shuffling.


```cpp
// Shuffler.hpp
class Shuffler {
public:
    template <typename T>
    static void shuffle(T& container);
};

// Shuffler.cpp
template <typename T>
void Shuffler::shuffle(T& container) {
    std::random_device rd;
    std::mt19937 g(rd());
    std::shuffle(container.begin(), container.end(), g);
}

// Deck.cpp (Modified)
void Deck::initializeDeck() {
    deck.clear();
    char suits[4] = {'S', 'H', 'D', 'C'};
    for (char suit : suits) {
        for (int i = 1; i <= 13; ++i) {
            deck.emplace_back(i, suit);
        }
    }
    Shuffler::shuffle(deck);
}

```
