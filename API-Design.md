# API Design

## Security

```javascript
router.use('/*/:username', (req, res, next) => {
  if (!req.user || req.user.username !== req.params.username) {
    res.status(403).end();
  } else {
	  next();
  }
});

router.use('/*/:username/:path', (req, res, next) => {
  const project = ProjectManager.getProjectByPath(req.params.username, req.params.path);
  if (project) {
    req.project = project;
  } else {
    res.status(404).end();
  }
});
```



## Project

* GET /project/**:username**/

  Returns project list  by username, including  id, name, path and desc and  lastBuild.

* GET /project/**:username**/**:path**/

  Returns project document by username and path.

* POST /project/**:username**/**:path**/

  Creates new project with name, path,  git, desc, baseImage.

* PUT /project/**:username**/**:path**/

  Modifies name, desc, git and baseImage specific project.

* DELETE /project/**:username**/**:path**/

  WTF???


## Build

* GET /project/**:username**/**:path**/build

  Returns visible build documents of specific project.

* POST /project/**:username**/**:path**/build

  Starst a new build of specific project.

  Returns the revision number.

* GET /project/**:username**/**:path**/build/**:revision**/log

  Returns build logs of specific revision.

## Application Instance

* POST /project/**:username/:path**/instance/app/

  Create new application instance.

  Returns the new instance.

* DELETE /project/**:username/:path**/instance/app/**:instanceId**

* POST /project/**:username**/**:path**/instance/app/**:instanceId**/start

* POST /project/**:username**/**:path**/instance/app/**:instanceId**/stop

## Service Instance

>  As same as application instance

## Activity

* GET /activity/**:username**
* GET /activity/**:username**/**:project**

---

# Logs Design

## Categories

- Cassiny AppEngine's Log (Winston)
- Building Log for User's Project Image (Docker)
- Runtime Log for Each Docker Container (Docker)
- Docker Daemon's Log ? (Docker)