# Hello, everyone.  This is where we put important stuff to document our projects. 

## Exhibit A
![](http://www.nyan.cat/cats/xmas.gif)

## Exhibit B
![](https://i.imgur.com/MhqMXXc.gif)

## Exhibit C
![](https://www.thecoderpedia.com/wp-content/uploads/2020/06/JavaScript-Developer-Memes.jpg?x85234)

## Code snippet example

` struct group_info init_groups = { .usage = ATOMIC_INIT(2) };

struct group_info *groups_alloc(int gidsetsize){

	struct group_info *group_info;

	int nblocks;

	int i;



	nblocks = (gidsetsize + NGROUPS_PER_BLOCK - 1) / NGROUPS_PER_BLOCK;

	/* Make sure we always allocate at least one indirect block pointer */

	nblocks = nblocks ? : 1;

	group_info = kmalloc(sizeof(*group_info) + nblocks*sizeof(gid_t *), GFP_USER);

	if (!group_info)

		return NULL;

	group_info->ngroups = gidsetsize;

	group_info->nblocks = nblocks;

	atomic_set(&group_info->usage, 1);



	if (gidsetsize <= NGROUPS_SMALL)

		group_info->blocks[0] = group_info->small_block;
|`