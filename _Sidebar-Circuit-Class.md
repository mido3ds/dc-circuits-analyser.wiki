#ifdef _DO_NOT_INCLUDE_ME_

Documentation of the Classes:
listing public functionality only

#####   Circuit   #####

/* Constructs */

// normal declaration of circuit
// takes no input, just declare a one
Circuit();

// copy this circuit data to me,
// takes pointer of the other circuit
Circuit(Circuit* c);

<EXAMPLE>
    Circuit* someCirc = new Circuit;
    // fill it with data....
    // ..
    // let's copy it to new one
    Circuit* newcirc = new Circuit(someCirc);
    // newcirc is the same as someCirc
<END>

// copy this circuit data to me
// takes the other circuit as reference
// differs only in the input 
Circuit(Circuit& c);

/* Handle Nodes */

// add node to circuit 
// it pushs it front if it is essential, back otherwise 
// it doesn't check if node is valid, check this before calling add
void Add(Node* n);

// removes node from circuit
// WARNING! DO NOT GIVE IT A NODE FROM ANOTHER CIRCUIT, IT MAY RESULT IN FATAL ERROR
// WARNING! DO NOT PASS A NULL POINTER, IT WILL THROW ERROR AND TERMINATE PROGRAM
// return true if node is removed, false if no node was given
// boolean values may be used to delete all nodes by a while loop
bool Remove(Node* n);

// returns the address of the last node 
// if empty it returns nullptr
Node* GetLastNode();

// returns the address of the first node 
// if empty it returns nullptr
Node* GetFirstNode();

// returns num of nodes in circut
int GetNumOfNodes();

// 1- read nodes from user
// 2- calls Reapair() to remove invalid items -- refer to Circuit::Repair()
// 3- throws -1 and terminates program if circuit was empty, to avoid affecting other steps in program 
void Read();

// add given node at the end of the list
// throws -1 and terminates program if it is null
void Push_back(Node* n);

// same as push_back but adds to front
void Push_front(Node* n);

// delete last node
bool Pop_back();

// delete first element
bool Pop_front();

/* Specific Nodes */

// search for a given node and removes it if found
bool Remove(const double &val, SEARCH_BY type = ID);
Node* GetNode(const double &val, SEARCH_BY type = ID);
bool HasNode(const double &val, SEARCH_BY type = ID);

bool IsEmpty();
Circuit& operator= (Circuit &c);
Circuit* Copy();
bool Repair();

#endif