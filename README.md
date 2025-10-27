Vault
==================

```powershell
Set-Alias -Name kn -Value kubectl.exe
```

```bash
# 切換namespace
kubectl.exe config set-context --current --namespace=vault
```

### add hashicorp helm repo
kubectl create namespace vault
helm repo add hashicorp https://helm.releases.hashicorp.com -n vault
helm repo update -n vault
 

### HA/生產用（Raft 整合儲存，3 節點）


helm upgrade --install vault hashicorp/vault -n vault -f values-raft.yaml
helm upgrade vault -n vault hashicorp/vault -f values-raft.yaml
helm uninstall vault -n vault


helm status vault -n vault
helm get manifest vault -n vault


### 初始化（init）與解封（unseal）

Raft 模式需要一次性初始化並取得「解封 Key 與 Root Token」。

# 進到其中一個 Pod
kubectl -n vault exec -it vault-0 -- sh

# 在 Pod 內執行（請保管輸出內容）
vault operator init -key-shares=3 -key-threshold=2

# 之後用其中 2 把 Key 對每個節點做解封（首次或重啟後）
vault operator unseal <UnsealKey1>
vault operator unseal <UnsealKey2>

# 用 Root Token 登入確認
vault login <RootToken>
vault status
exit

# 範例 vault operator init
Unseal Key 1: 
Unseal Key 2: 
Unseal Key 3: 

Initial Root Token: 

Vault initialized with 3 key shares and a key threshold of 2. Please securely
distribute the key shares printed above. When the Vault is re-sealed,
restarted, or stopped, you must supply at least 2 of these keys to unseal it
before it can start servicing requests.

Vault does not store the generated root key. Without at least 2 keys to
reconstruct the root key, Vault will remain permanently sealed!

It is possible to generate new unseal keys, provided you have a quorum of
existing unseal keys shares. See "vault operator rekey" for more information.

若要自動解封，請改用雲端 KMS（AWS KMS、GCP KMS、Azure Key Vault…）並在 Helm server.ha.raft.config 或外掛設定加上 seal "awskms"/"gcpckms"/...，參考官方文件。


### Create Ingress

kn apply -f .\vault-ingress.yaml -n vault