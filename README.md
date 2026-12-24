# Resource Base

![The list of shared links on the left, and one post with votes and comments on the right](docs/cover.jpg)

A website where students share the free courses, videos and articles that actually helped them, so the next person does not have to search from zero. This repo is the website. The server is in [Resource-Base-Backend](https://github.com/Pritom2357/Resource-Base-Backend).

## The problem

The internet is full of free lessons, and that is exactly the difficulty. A beginner who wants to learn SQL finds thousands of links and no way to tell which ones are good. The best advice usually sits in a chat group, where it disappears after a week.

## The solution

Resource Base gives that advice a permanent home:

- **Share** a set of links as one post, with a short note about why they are good
- **Vote and comment**, so the useful posts rise to the top
- **Search** by word, tag or category
- **Bookmark** what you want to read later
- **Pick your interests** and get a home page made for you

## The thinking behind it

- **Sharing should take seconds.** Paste a link and the site reads its title, picture and description for you.
- **Do not fill the site with copies.** While you write a post, it checks whether someone already shared the same link.
- **Give people a reason to help.** Members earn bronze, silver and gold badges as they contribute.
- **Say it when it happens.** Comments and new posts about your interests appear as live notifications, without reloading the page.

## The result

A complete app with sign-up, posts, votes, comments, bookmarks, notifications and profiles. The pictures above come from the real app, running on a computer with sample data.

The online version is currently switched off, so run it yourself with the steps below.

## Run it yourself

1. Start the [server](https://github.com/Pritom2357/Resource-Base-Backend) first.
2. In this folder:
   ```bash
   npm install
   npm run dev
   ```
3. Open `http://localhost:5173`.

If the server is not on `http://localhost:3000`, create a file named `.env` with `VITE_API_URL=<its address>`.

## Where things are

| Folder in `src/components/` | Contents |
| --- | --- |
| `pages/` | One file for each page |
| `resources/` | Creating, editing and listing posts |
| `layout/` | Header, sidebar, search and the text editor |
| `context/` | Login, live notifications and saved results |

Built with React 19, Tailwind CSS, Tiptap and Socket.io.
