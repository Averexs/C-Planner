# Camera Planner

A self-hosted, browser-based editor for planning security camera placement. Docker Compose runs the web server and stores saved plans in a named volume.
## Quick start (no clone needed)

Create a folder, save this as `docker-compose.yml`, then run `docker compose up -d`:

```yaml
services:
  planner:
    image: ghcr.io/averexs/c-planner:latest
    ports:
      - 8080:8080
    environment:
      PLANNER_DATA: /plans
    volumes:
      - ./config:/config
      - ./plans:/plans
    restart: unless-stopped
volumes:
  config:
  plans:
```

Open http://localhost:8080 (or http://SERVER-IP:8080 from a tablet). Projects are saved as JSON files in `./plans` next to the compose file.

Update to the newest version: `docker compose pull && docker compose up -d`
Open [http://localhost:8080](http://localhost:8080) on the Docker host. Run `docker compose down` to stop it. The `plans` volume retains projects across restarts and image updates. Back up that volume to preserve your projects and PDF backgrounds. It is a Docker-managed named volume, so a local `plans/` directory beside `compose.yaml` will not show the saved projects. Run `docker compose exec planner sh -c 'ls -la "$PLANNER_DATA"'` to list project files, or use **Open** in the app. If saving fails, check `docker compose logs planner`.

On startup, the container copies its bundled `server.py` and `static/` files to `/config` and starts the app there. Each restart refreshes those app files from the image, overwriting local edits to those files. Compose mounts `config:/config` for the app files and `plans:/plans` for saved projects.

For host directories, use distinct bind mounts such as `/var/docker/c-planner/config:/config` and `/var/docker/c-planner/plans:/plans`. The default startup prepares ownership of the config and plans mount directories and existing project files, then drops to the unprivileged `planner` account before copying app files or starting the server. Compose needs no `user:` entry. If you set `user:` yourself, the specified user must already have access to both mounts. Use dedicated folders for these mounts. To switch an existing stack to `/plans`, keep the same host folder or named volume, change the mount destination to `/plans`, and set `PLANNER_DATA: /plans`. Existing stacks can also keep their `/data` mount and settings.

From another device on your private network, open `http://DOCKER_HOST_IP:8080` using the Docker host’s LAN IP. If host port 8080 is in use, change the first number in `8080:8080`. The app has no accounts and anyone who can reach it can read and edit its projects. Concurrent saves to the same project use the last completed save.

The **Dark mode** button in the header switches the editor theme. The browser remembers your choice.

## Plan a layout

1. Choose **Import PDF** and enter the page number, or start with **New** and draw a plan. The selected PDF page is rendered into a background image. To work on another floor, create and save a separate project.
2. Drag with **Wall** or **Room** to draw, and click with **Label** to place text. To add an opening, drag **Door**, **Doorway**, or **Window** along a wall or room edge from one end of the opening to the other. For a swing door, start at the hinge. Start an opening close to a drawn wall or room edge and drag to set its width. Both ends snap to that edge. Wall strokes snap to nearby corners and wall edges, and nearly horizontal or vertical strokes straighten automatically. This works with Snap to grid turned off. Hold Shift when starting a wall or opening to draw it freely. Openings create gaps in aligned drawn walls and remain overlays on imported PDF backgrounds. Select an opening to move, resize, or delete it.
3. Use **Set scale** and drag between two points with a known distance. Enter a value such as `12 ft` or `3.5 m`. By default, one grid square represents 1 ft. For an imported PDF, calibrate against a known distance before relying on the measurements. The selected unit applies to dimensions, object coordinates, and camera range. **Snap to grid** is off by default. Turn it on in the canvas toolbar when you want to align to the grid.
4. Drag **Camera** from the toolbar onto the plan, or select it and click on the plan. Drag the body to move it and the circular handle to aim it. Adjust the horizontal FOV, direction, or range in **Properties**. New cameras start with a 100° horizontal FOV.
5. Use **Save project** to write the project to the server. Use **Open** to work on it again.

Choose **Export PDF**, then select **Save as PDF** in the browser’s print dialog. The landscape page fits the full drawing, including any imported background and camera coverage, regardless of the current zoom or selection.

Use the mouse wheel to zoom around the pointer, the middle button or **Pan** to move the canvas, and **Fit** to frame the drawing. Ctrl/Cmd+Z undoes an edit, Ctrl/Cmd+Shift+Z redoes it, and Delete removes the selected object.

This editor models two-dimensional horizontal coverage sectors. The sectors extend through walls and depend on the range you enter. Check mounting height, obstructions, usable image detail, and actual sight lines before installing. Imported PDFs are limited to 25 MiB and rendered at up to 2,800 pixels on the longest edge. Drafting tools cover basic floor plans and overlays. They do not import editable PDF geometry or provide CAD constraints.

## Run outside Docker

With Python 3.9 or newer and Poppler's `pdfinfo` and `pdftoppm` on the path, run `python server.py`. It listens on port 8080 on all interfaces and defaults to storing projects in `./data`. Set `PLANNER_DATA` to use a different storage directory.

## Build from source

    git clone https://github.com/Averexs/C-Planner.git
    cd C-planner
    # in docker-compose.yml, swap "image:" for "build: ."
    docker compose up -d --build
