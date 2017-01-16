Design Document

# Data Structure Design

## Project Collection

```javascript
{
  _id: ObjectId,						// Id of this project
  owner: ObjectId, index,				// Id of 'HenryLi'
  name: String,							// 'Henry's Demo Project'
  desc: String,
  path: String, index, unique			// 'demo'
  git: {
    repository: {
      url: String						// 'https://github.com/MagicCube/scaffold.git'
      username: String					// 'henry1943@163.com'
      password: String					// 'abc123'
    },
    branch: String						// 'master'
  },
  baseImage: Ref to Image,
  createTime: Date,
  lastModifyTime: Date,
  lastBuild: Build,						// sub-doc
  applicationInstances: [ ApplicationInstance ],
  serviceInstances: [ ServiceInstance ]
}
```

## Build Collection

```javascript
{
  _id: ObjectId,
  project: ref, index
  revision: String, index   		// 12
  hidden: boolean, index
  git: {
    commit: {
      message: String				// Last commit message
      hash: String					// '8663270', Last commit hash
    }
    branch: String					// 'master'
  }
  status: Number, index				// building=0, successful=200, fail=500, cancelled=501
  image: Ref to Image
  startTime: Date,
  endTime: Date,
}
```

## Image Collection

```javascript
{
  _id: ObjectId,
  tag: String,
  version: String,
  owner: Ref to User,
  createTime: Date
}
```

## Service Collection

```javascript
{
  _id: ObjectId,
  name: String						// MongoDB 3.x
  image: Ref to Image,
  createTime: Date
}
```

## ServiceInstance Sub-doc

```javascript
{
  _id: ObjectId,
  service: Service,
  status: Number		// stopped=0,running=1,paused=2
  createTime: Date,
  lastStartTime: Date,
  lastModifyTime: Date,
  payloads: {
    memory: 100
  }
}
```

## ApplicationInstance Sub-doc

```javascript
{
  _id: ObjectId,
  build: {
    revision: Number,
    image: Ref to Image
  },
  host: String,
  port: Number,
  status: Number,
  createTime: Date,
  lastStartTime: Date,
  lastModifyTime: Date,
  payloads: {
    memory: 200
  }
}
```

## Activity Collection

```javascript
{
  _id: ObjectId,
  subjectPath: String,

  // create/modify/delete project
  // create/modify/delete/stop/start/restart application instance
  // create/modify/delete/stop/start/restart service instance
  // build revision
  operation: String,
  objectPath: String,
  project: Ref to Project,
  createTime: Date
}
```





----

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