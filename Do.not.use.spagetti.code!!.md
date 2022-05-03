Допустим у тебя было так
```C++
class Actor{
public:
    int hp;
};

class Player{
public:
    Actor actor;
};
```

и 100500 мест вида
`player.actor.hp`

Дальше ты решаешь поменять реализацию класса `Player` для каких-то целей. Например так
```C++
class Player{
public: 
    int hp;
};
```
И ты должен будешь во всех 100500 местах удалить `.actor`. Это утомительно, и возможно ты вообще откажешься от изменения, не смотря на то что оно полезно.
А если бы изначально класс `Player` у тебя выглядел вот так:
```C++
class Player{
    Actor _actor;
public:
    int getHp() const{
        return _actor.hp;
    }
};
```
То тебе пришлось бы поменять только в одном месте 
```C++
class Player{
    int _hp;
public:
    int getHp() const{
        return _hp;
    }
};
```
Все. Остальной код у тебя бы продолжил работать без каких либо изменений!