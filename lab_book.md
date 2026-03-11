Q1

grid.h:

```c++
#include <iostream>
#include <fstream>

template<class T>
class Grid
{
public:
    Grid() {}
    ~Grid() {}

    void LoadGrid(const char filename[])
    {
        std::ifstream inputFile(filename);
        for (int y = 0; y <= 8; y++)
        {
            for (int x = 0; x <= 8; x++)
            {
                inputFile >> m_grid[x][y];
            }
        }
        inputFile.close();
    }

    void SaveGrid(const char filename[])
    {
        std::ofstream outputFile(filename);
        for (int y = 0; y <= 8; y++)
        {
            for (int x = 0; x <= 8; x++)
            {
                outputFile << m_grid[x][y];
                if (x < 8)
                    outputFile << " ";
            }
            outputFile << std::endl;
        }
        outputFile.close();
    }

private:
    T m_grid[9][9]; // uses place holder T
};

```


main.cpp:

```c++
#include <iostream>
#include "Grid.h"

using namespace std;

int main(int argc, char** argv)
{
    // Creating a Grid that stores integers
    Grid<int> grid;
    grid.LoadGrid("Grid1.txt");
    grid.SaveGrid("OutGrid.txt");

    cout << "Grid loaded and saved!" << endl;
    system("pause");
    return 0;
}
```

Reflection:

Turning the grid into a template class makes it a lot more flexible. Instead of locking the 2D array to just integers, using T m_grid[9][9] lets me decide the data type over in main by typing Grid<int>. The weirdest part was having to move all my code out of the .cpp file and into the .h header file. It feels wrong to put the actual loops and logic in the header, but it makes sense that the compiler needs to see the whole blueprint at once to figure out what to do with the placeholder T.



Question 2:

Main.cpp

```c++
#include <iostream>
#include "Grid.h"

using namespace std;

int main(int argc, char** argv)
{
    // Creating a Grid that stores integers
    Grid<float> grid;
    grid.LoadGrid("Grid1.txt");
    grid.SaveGrid("OutGrid.txt");

    cout << "Grid loaded and saved!" << endl;
    system("pause");
    return 0;
}
```

reflection: Changing the template type from int to float in main() was straight forward. I didn't have to touch the Grid.h file at all. By putting a breakpoint after LoadGrid(), I checked the Locals window and confirmed that m_grid was indeed storing floats now (showing the extra decimal precision). It proves that template classes are a huge time saver because one piece of code can handle any data type I throw at it.


Question 3:

```c++
#include <iostream>
#include <fstream>

using namespace std;

bool binarySearch(int* list, int size, int value) {
    if (size == 0) {
        return false;
    }

    int mid = size / 2;

    if (list[mid] == value) {
        return true;
    }

    if (list[mid] > value) {
        return binarySearch(list, mid, value);
    }
    else {
        return binarySearch(list + mid + 1, size - mid - 1, value);
    }
}

bool binarySearchIterative(int* list, int size, int value) {
    int low = 0;
    int high = size - 1;

    while (low <= high) {
        int mid = low + (high - low) / 2;

        if (list[mid] == value) {
            return true;
        }

        if (list[mid] > value) {
            high = mid - 1; // Discard upper half
        }
        else {
            low = mid + 1;  // Discard lower half
        }
    }
    return false;
}

int main() {
    int myArray[100];
    ifstream inputFile("binarysearchIn.txt");

    // Check if file opened correctly
    if (!inputFile.is_open()) {
        cout << "Error: Could not open binarysearchIn.txt" << endl;
        return 1;
    }

    // Put integers into array from file
    for (int i = 0; i < 100; i++) {
        inputFile >> myArray[i];
    }
    inputFile.close();

    // Pick a number to search
    int target = 85;

    // Test Recursive
    bool foundRec = binarySearch(myArray, 100, target);
    cout << "Recursive search for " << target << ": " << (foundRec ? "Found!" : "Not Found.") << endl;

    // Test Iterative
    bool foundIter = binarySearchIterative(myArray, 100, target);
    cout << "Iterative search for " << target << ": " << (foundIter ? "Found!" : "Not Found.") << endl;

    system("pause");
    return 0;
}
```

reflection: Writing the iterative version using a while loop felt a lot more natural and readable to me. The logic of just moving the "low" and "high" index markers makes sense. The recursive version was confusing at first because the prototype they gave us didn't have "low" and "high" parameters. I had to learn how to use pointer math to literally pass a shifted memory address (like list + mid + 1) into the next function call to shrink the array size. While the recursive code is technically fewer lines, I prefer the design intent of the iterative one because it doesn't risk overflowing the stack and the logic is easier to follow at a glance.
