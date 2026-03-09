Q1

grid.h:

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




main.cpp:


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


Reflection:

Turning the grid into a template class makes it a lot more flexible. Instead of locking the 2D array to just integers, using T m_grid[9][9] lets me decide the data type over in main by typing Grid<int>. The weirdest part was having to move all my code out of the .cpp file and into the .h header file. It feels wrong to put the actual loops and logic in the header, but it makes sense that the compiler needs to see the whole blueprint at once to figure out what to do with the placeholder T.
