from flask import Flask, request, jsonify
import requests
import json
import re

app = Flask(__name__)

# ========== 配置区（请修改为你的实际值）==========
DEEPSEEK_API_KEY = "sk-xxxxxxxxxxxxxxxx"  # 替换为你的DeepSeek Key
FEISHU_APP_ID = "your_app_id"              # 稍后填写
FEISHU_APP_SECRET = "your_app_secret"      # 稍后填写
BOT_WEBHOOK = "https://open.feishu.cn/open-apis/bot/v2/hook/xxxxx"  # 群机器人地址
# ============================================

# 知识库（简化版，实际可从多维表格读取）
KNOWLEDGE_BASE = {
    "登录": {
        "answer": """您好，关于登录问题，请按以下步骤排查：

1️⃣ 检查账号密码是否正确（注意大小写）
2️⃣ 点击「忘记密码」重置密码
3️⃣ 清除浏览器缓存后重试
4️⃣ 如果还不行，请回复「人工」，我们将安排技术同事协助

希望以上能帮到您！""",
        "score": 0.9
    },
    "支付": {
        "answer": """您好，关于支付失败问题：

💰 请检查：
1. 网络连接是否正常
2. 账户余额是否充足
3. 银行卡/支付宝/微信是否限额

建议先更换支付方式试试，如仍失败请回复「人工」获取帮助。""",
        "score": 0.9
    },
    "卡顿": {
        "answer": """您好，关于APP卡顿问题：

📱 优化建议：
1. 清理APP缓存：设置 → 通用 → 存储空间 → 清理
2. 更新到最新版本
3. 重启手机
4. 卸载后重新安装

试试以上方法，通常能解决问题！""",
        "score": 0.9
    },
    "报表": {
        "answer": """您好，关于报表导出问题：

📊 操作指引：
1. 先选择时间范围
2. 点击「导出」按钮
3. 等待下载完成

如果导出失败，可以：
- 更换浏览器（推荐Chrome）
- 清除浏览器缓存
- 联系技术支持获取帮助""",
        "score": 0.9
    },
    "发票": {
        "answer": """您好，关于发票问题：

🧾 发票说明：
1. 电子发票：提交后24小时内发送至注册邮箱
2. 纸质发票：3-5个工作日寄出
3. 如需修改开票信息，请在订单详情页申请

请查收邮箱，有问题随时联系我们！""",
        "score": 0.9
    }
}
DEFAULT_ANSWER = """感谢您的反馈！

您的问题我们已记录，由于情况较复杂，已转交人工客服处理，预计24小时内回复您。

如需紧急处理，可回复「人工」或拨打客服热线 400-xxx-xxxx。"""

def get_feishu_token():
    """获取飞书访问令牌"""
    url = "https://open.feishu.cn/open-apis/auth/v3/tenant_access_token/internal"
    data = {"app_id": FEISHU_APP_ID, "app_secret": FEISHU_APP_SECRET}
    try:
        resp = requests.post(url, json=data, timeout=10)
        return resp.json().get("tenant_access_token")
    except:
        return None

def send_to_group(message):
    """发送消息到群聊"""
    try:
        data = {"msg_type": "text", "content": {"text": message}}
        requests.post(BOT_WEBHOOK, json=data, timeout=5)
    except:
        pass

def call_deepseek(question, answer_template):
    """调用DeepSeek生成个性化回复"""
    if not DEEPSEEK_API_KEY:
        return answer_template
    
    url = "https://api.deepseek.com/v1/chat/completions"
    headers = {
        "Authorization": f"Bearer {DEEPSEEK_API_KEY}",
        "Content-Type": "application/json"
    }
    
    prompt = f"""请根据以下标准答案，生成一个友好、亲切的回复给代理商。

代理商问题：{question}

标准答案：{answer_template}

要求：
1. 使用「您好」开头
2. 保持亲切友好的语气
3. 如果答案中有步骤，用序号列出
4. 结尾加上「祝您使用愉快！」

生成回复："""

    data = {
        "model": "deepseek-chat",
        "messages": [{"role": "user", "content": prompt}],
        "temperature": 0.7,
        "max_tokens": 500
    }
    
    try:
        resp = requests.post(url, headers=headers, json=data, timeout=15)
        if resp.status_code == 200:
            return resp.json()["choices"][0]["message"]["content"]
    except:
        pass
    
    return answer_template

def search_knowledge(question):
    """从知识库检索答案"""
    question_lower = question.lower()
    
    for keyword, value in KNOWLEDGE_BASE.items():
        if keyword in question_lower:
            return value["answer"], value["score"], keyword
    
    return DEFAULT_ANSWER, 0.3, None

@app.route("/webhook", methods=["POST"])
def webhook():
    """飞书消息回调"""
    try:
        data = request.json
        print(f"收到消息: {json.dumps(data, ensure_ascii=False)}")
        
        # 解析消息
        event = data.get("event", {})
        if event.get("type") != "message":
            return jsonify({"code": 0})
        
        message = event.get("message", {})
        if message.get("message_type") != "text":
            return jsonify({"code": 0})
        
        # 获取发送者信息
        sender = message.get("sender_id", {})
        open_id = sender.get("open_id")
        
        # 获取消息内容
        content = json.loads(message.get("content", "{}"))
        user_question = content.get("text", "")
        
        # 忽略机器人消息
        if "机器人" in user_question or "@" in user_question:
            return jsonify({"code": 0})
        
        print(f"用户问题: {user_question}")
        
        # 检索知识库
        answer, score, matched_keyword = search_knowledge(user_question)
        
        # 如果匹配度高，AI回复；否则转人工
        if score >= 0.8:
            # 生成个性化回复
            final_reply = call_deepseek(user_question, answer)
            
            # 发送回复（这里简化，实际需要发送给用户）
            print(f"AI回复: {final_reply}")
            
            # 记录到多维表格（可选，通过API）
        else:
            # 转人工，通知群
            notify_msg = f"""🔔 【需要人工处理】

问题：{user_question}
匹配度：{score:.0%}

请尽快处理！"""
            send_to_group(notify_msg)
        
        return jsonify({"code": 0})
        
    except Exception as e:
        print(f"错误: {e}")
        return jsonify({"code": 0})

@app.route("/health", methods=["GET"])
def health():
    """健康检查"""
    return jsonify({"status": "ok"})

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)