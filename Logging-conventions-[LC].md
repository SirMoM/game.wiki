```diff



+ When to log where - a first shot




```
# ToC
1. [A few advices](#A-few-advices)
    1. [Debug Level](#Debug-Level)
    1. [Info Level](#Info-Level)
    1. [Warning Level](#Warning-Level)  
    1. [Error Level](#Error-Level)  
1. [A Proposal how to start inline logging without logging confign](#A-Proposal-how-to-start-inline-logging-without-logging-config)  

# A few advices
##### Debug Level
- Use debug level only for detail debugging information, especially when the data is big or the frequency is high, such as records of algorithm internal state changes in a for-loop.
```python
def complex_algorithm(items):
    for i, item in enumerate(items):
        # do some complex algorithm computation
        logger.debug('%s iteration, item=%s', i, item)
```
##### Info Level
- Use info level for routines, for example, handling requests or server state changed
```python
def handle_request(request):
    logger.info('Handling request %s', request)
    # handle request here
    result = 'result'
    logger.info('Return result: %s', result)

def start_service():
    logger.info('Starting service at port %s ...', port)
    service.start()
    logger.info('Service is started')
```
##### Warning Level
- Use warning when it is important, but not an error, for example, when a user attempts to login with wrong password or connection is slow
```python
def authenticate(user_name, password, ip_address):
    if user_name != USER_NAME and password != PASSWORD:
        logger.warn('Login attempt to %s from IP %s', user_name, ip_address)
        return False
    # do authentication here
```
##### Error Level
- Use error level when something is wrong, for example, an exception is thrown, IO operation failure or connectivity issue
```python
def get_user_by_id(user_id):
    user = db.read_user(user_id)
    if user is None:
        logger.error('Cannot find user with user_id=%s', user_id)
        return user
    return user
```
- It is always a good practice to record when something goes wrong, but it won’t be helpful if there is no traceback. You should capture exceptions and record them with traceback
```python
try:
    open('/path/to/does/not/exist', 'rb')
except (SystemExit, KeyboardInterrupt):
    raise
except Exception, e:
    logger.error('Failed to open file', exc_info=True)
```
-_By calling logger methods(logger.error("someshit")) with exc_info=True parameter, traceback is dumped to the logger: logger.error("someshit", exc_info=True)_


# A Proposal how to start inline logging without logging config
```python
# i'm assuming that the basic level is info
parent_dir = os.path.dirname(os.getcwd())
logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)
# logger.setLevel(logging.INFO)

# create a file handlers
handler_INFO = logging.FileHandler(os.path.join(parent_dir, "logs/GameLog.log"))
handler_DEBUG = logging.FileHandler(os.path.join(parent_dir, "logs/GameDebug.log"))
handler_ERR = logging.FileHandler(os.path.join(parent_dir, "logs/GameError.log"))
handler_INFO.setLevel(logging.INFO)
handler_DEBUG.setLevel(logging.DEBUG)
handler_ERR.setLevel(logging.ERROR)

# create a logging format
formatter = logging.Formatter('%(asctime)s - %(name)s - %(levelname)s - %(message)s')
handler_INFO.setFormatter(formatter)
handler_DEBUG.setFormatter(formatter)
handler_ERR.setFormatter(formatter)
# add the handlers to the logger
logger.addHandler(handler_DEBUG)
logger.addHandler(handler_INFO)
logger.addHandler(handler_ERR) 
```