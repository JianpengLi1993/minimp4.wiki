```
#include "WordFrequency.h"
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "input.h"
#include "pointerCheck.h"
#include "list.h"

#define BUF_SIZE 16

#include <memory.h>
#include <stdlib.h>
#include <string.h>
#include "pointerCheck.h"

#define MAX_CHAR_IN_WORD 255

typedef struct Input_T {
    char word[MAX_CHAR_IN_WORD];
    int count;
} Input;

Input *InputNew(const char *word)
{
    Input *newInput = (Input *)malloc(sizeof(Input));
    CHECK_NULL_RETURN_NULL(newInput);

    memset(newInput, 0, sizeof(Input));
    strncpy(newInput->word, word, MAX_CHAR_IN_WORD);
    newInput->count = 1;

    return newInput;
}

char *InputGetWord(Input *input)
{
    CHECK_NULL_RETURN_NULL(input);
    return input->word;
}

int InputGetWordCount(Input *input)
{
    CHECK_NULL_RETURN_ZERO(input);
    return input->count;
}

void InputSetWordCount(Input *input, int count)
{
    CHECK_NULL_RETURN_VOID(input);
    input->count = count;
}

int InputCountCompare(void *inputA, void *inputB) {
    int result = ((Input *)inputA)->count - ((Input *)inputB)->count;
    return result;
}

bool InputWordEqual(void *inputA, void *inputB) {
    if (0 == strncmp(((Input *)inputA)->word, ((Input *)inputB)->word, MAX_CHAR_IN_WORD)) {
        return true;
    } else {
        return false;
    }
}

void InputFree(Input **input)
{
    CHECK_NULL_RETURN_VOID(input);
    CHECK_NULL_RETURN_VOID(*input);
    free(*input);
    *input = NULL;
}

typedef struct List_T {
    void *node;
    struct List_T *next;
} List;

List *ListNew(void *node)
{
    List *newList = (List *)malloc(sizeof(List));
    CHECK_NULL_RETURN_NULL(newList);

    memset(newList, 0, sizeof(List));
    newList->node = node;
    newList->next = NULL;

    return newList;
}

void *ListGet(List *list)
{
    CHECK_NULL_RETURN_NULL(list);
    return list->node;
}

void ListSet(List *list, void *node)
{
    CHECK_NULL_RETURN_VOID(list);
    list->node= node;
}

List *ListNext(List *list)
{
    CHECK_NULL_RETURN_NULL(list);
    return list->next;
}

static void ListSwap(List *listA, List *listB)
{
    CHECK_NULL_RETURN_VOID(listA);
    CHECK_NULL_RETURN_VOID(listB);
    void *tempNode;
    tempNode= listA->node;
    listA->node = listB->node;
    listB->node= tempNode;
}

char *WordFrequencyFunc(const char *input)
{
    CHECK_NULL_RETURN_NULL(input);
    char *newInputString = (char *)malloc(strlen(input) + 1);
    CHECK_NULL_RETURN_NULL(newInputString);
    strcpy(newInputString, input);

    struct List_T *head = NULL;
    char *delim = " ";
    char *word = strtok(newInputString, delim);

    while (NULL != word) {
        struct Input_T *newWord = InputNew(word);
        if (NULL != newWord) {
            struct List_T *tail = ListNew(newWord);
            head = ListAppend(head, tail);
        }
        word = strtok(NULL, delim);
    }
    free(newInputString);
    newInputString = NULL;

    struct List_T *countedList = NULL;
    List *current = head;
    do {
        struct Input_T *newWord = (struct Input_T *)ListGet(current);
        if (NULL != newWord) {
            struct List_T *exist = ListFind(countedList, newWord, InputWordEqual);
            if (NULL != exist) {
                struct Input_T *oldWord = (struct Input_T *)ListGet(exist);
                int currentCount = InputGetWordCount(oldWord) + 1;
                InputSetWordCount(oldWord, currentCount);
                InputFree(&newWord);
            } else {
                struct List_T *tail = ListNew(newWord);
                countedList = ListAppend(countedList, tail);
            }
        }
        current = ListNext(current);
    } while (NULL != current);
    ListFree(&head);

    if (NULL != countedList) {
        countedList = ListSort(countedList, InputCountCompare);
    }

    char *resultString = (char *)malloc(BUF_SIZE);
    if (NULL != resultString) {
        memset(resultString, 0, BUF_SIZE);
        char *lineString = (char *)malloc(BUF_SIZE);
        if (NULL != lineString) {
            current = countedList;
            while (NULL != current) {
                Input *input_T = (Input *)ListGet(current);
                snprintf(lineString, BUF_SIZE, "%s %d", InputGetWord(input_T), InputGetWordCount(input_T));
                strncat(resultString, lineString, BUF_SIZE);

                current = ListNext(current);
                if (NULL != current) {
                    strncat(resultString, "\n", BUF_SIZE);
                }
            }
        }
        free(lineString);
        lineString = NULL;
    }
    ListFree(&countedList);
    return resultString;
}
```