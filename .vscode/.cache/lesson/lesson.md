# Lesson: 53: To-Do List App (List)

Cheat concern: medium

## Estimated time

~60 minutes

## Goal

Write a C# to-do list program with a menu for adding, removing and viewing tasks.

## Concepts

while loops, a menu with if / else if or switch, List<string>, Add(), Remove(), Count, and optional methods.

## Instructions (step by step)

Lesson: To-Do List App (List). The student writes a C# to-do list program with a menu for adding, removing and viewing tasks.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. The menu. The student shows the four choices and reads one, in a loop that ends with Quit. Start with only Quit working. A yellow warning about a possible null value after Console.ReadLine is fine for now.
3. Add and view. The list is created before the loop. The student adds a task and shows all tasks, with a message when the list is empty. Numbers in front of the tasks are nice but optional.
4. Remove. The student asks which task to remove, by name or by number, and says whether it worked. By number, people count from 1 and the list from 0.
5. Unknown choices. Anything that is not on the menu gets a message, and the menu comes back.
6. Test it. Have the student add two tasks, view, remove one, view, remove one that does not exist, type a wrong choice, and quit.
7. Explain it. Ask the student, in their own words, where the list is created, and why it matters for a program that repeats.

Common mistakes: creating the list inside the loop so tasks vanish, a loop that never ends, comparing a text choice with a number, removing by number without checking that it exists, forgetting that positions start at 0, break inside a switch leaving only the switch.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Build and test one menu choice at a time, and explain why that finds mistakes faster than writing everything first. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Show the menu**
   Student must show: The menu comes back after every choice until the user picks Quit.
3. **Add and view tasks**
   Student must show: Tasks can be added and shown, and an empty list gets its own message.
4. **Remove a task**
   Student must show: A chosen task is removed, and a task that does not exist gets a message and no error.
5. **Test the whole program**
   Student must show: The student used every menu choice and a wrong one in a single run, and everything worked.
6. **Explain it**
   Student must show: The student explains in their own words where the list is created, and why it matters for a program that repeats.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 10

- After checkpoint 1: "Checkpoint 1 of 6 done · about 50 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 40 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 30 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 20 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 10 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Repeat until told to stop

```csharp
bool running = true;
int lap = 0;
while (running)
{
    lap++;
    Console.WriteLine("Lap " + lap);
    if (lap == 3) running = false;
}
```

### Numbered output

```csharp
List<string> guests = new List<string> { "Tara", "Ben" };
for (int i = 0; i < guests.Count; i++)
    Console.WriteLine($"{i + 1}. {guests[i]}");
```

### Removing by position

```csharp
List<string> cards = new List<string> { "Ace", "King", "Ten" };
int position = 1;
if (position >= 0 && position < cards.Count)
    cards.RemoveAt(position);
Console.WriteLine(string.Join(" ", cards));
```

### Nothing in it yet

```csharp
List<int> bids = new List<int>();
if (bids.Count == 0)
    Console.WriteLine("No bids so far");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
