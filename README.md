#include <stdio.h>
#include <stdlib.h>

struct node {
    int data;
    struct node *left, *right;
};

int height(struct node* r) {
    if (r == NULL)
        return -1;
    int lh = height(r->left);
    int rh = height(r->right);
    return (lh > rh ? lh : rh) + 1;
}

int main() {
    struct node a = {1, NULL, NULL};
    struct node b = {2, NULL, NULL};
    a.left = &b;

    printf("Height = %d", height(&a));
    return 0;
}
