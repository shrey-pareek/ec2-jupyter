# EC2 Jupyter Demo

Small demo project for spinning up Jupyter on EC2 and testing image display.

## 0) Connect to EC2 via SSM and clone repo

On your laptop, start an SSM shell session to the instance:

```bash
aws ssm start-session --target <INSTANCE_ID>
```

Inside that EC2 shell, clone and enter the project:

```bash
git clone https://github.com/shrey-pareek/ec2-jupyter.git
cd ec2-jupyter
```

## 1) On EC2: check existing Jupyter servers first

```bash
uv run jupyter server list
```

If there are sessions running you will see something like

```bash
Currently running servers:
http://127.0.0.1:<port1>/?token=<token> :: /path/to/jupyter/root1
http://127.0.0.1:<port2>/?token=<token> :: /path/to/jupyter/root2
```

If you want to stop servers:

```bash
uv run jupyter server stop <port>
# expected output 
[JupyterServerStopApp] Shutting down server on <port>...
...
```

## 2) On EC2: setup project env

```bash
cd <path-to-repo>/ec2-jupyter
uv sync
# register kernel once for this VM user
uv run python -m ipykernel install --user --name ec2-jupyter --display-name "Python (ec2-jupyter)"
```

## 3) On EC2: start Jupyter (Terminal A)

```bash
nohup uv run jupyter lab --no-browser --ip 127.0.0.1 --port 8888 > /tmp/ec2-jupyter.log 2>&1 &
sleep 5
```

Get server URL + token (recommended):

```bash
uv run jupyter server list
```

You should see something like:
`http://127.0.0.1:8888/?token=... :: /path/to/ec2-jupyter`

If needed, fallback from logs:

```bash
grep -Eo 'http://127.0.0.1:8888/lab\?token=[^ ]+' /tmp/ec2-jupyter.log | tail -1
```

## 4) On your laptop: start SSM port forwarding (Terminal B)

```bash
aws ssm start-session \
  --target <INSTANCE_ID> \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["8888"],"localPortNumber":["8888"]}'
```

Keep this session running. You should see `Waiting for connections...` which indicates you can not connect to the server.

```bash
Starting session with SessionId: <SESSION_ID>
Port 8888 opened for sessionId <SESSION_ID>.
Waiting for connections.
```

## 5) Open Jupyter in browser (laptop)

```text
http://127.0.0.1:8888/lab?token=<TOKEN_FROM_STEP_3>
```

You will see the following on the `ssm start-session` terminal

```bash
Waiting for connections...

Connection accepted for session [<SESSION_ID>]
```

Use Safari if Chrome shows a blank `/lab` page.

## 6) Run the demo notebook

- Click on `Kernel`->`Change Kernel`->`Python(ec2-jupyter)`
- Open `demo_image.ipynb`
- Set `IMAGE_PATH`
- Run all cells

## Troubleshooting

- If `/lab` is blank, re-open the full URL with token (or try Safari).
- If token is unclear, run:
  `uv run jupyter server list`
- If no URL appears, inspect logs:
  `tail -n 80 /tmp/ec2-jupyter.log`
- If port is not listening:
  `ss -ltn | grep 8888`
- If browser says kernel not found, restart kernel and rerun cells.
