
javascript
import { Command } from "commander";
import { callGemini } from "../lib/gemini-client.js";
import fs from "fs-extra";
import { pushHistory } from "../lib/context.js";

export const genCmd = new Command("gen")
  .argument("<prompt...>")
  .description("Generate code or manifests")
  .action(async (promptParts) => {
    const prompt = promptParts.join(" ");
    const res = await callGemini(prompt);
    // Expect res.output contains file map or code; here we stub write example
    fs.ensureDirSync("../infra/manifests");
    fs.writeFileSync("../infra/manifests/generated.yaml", "# generated manifest\n");
    console.log("Generated infra/manifests/generated.yaml");
    pushHistory({ type: "gen", prompt, result: "generated.yaml" });
  });
Path: rd-agent/commands/apply.js

javascript
import { Command } from "commander";
import { execSync } from "child_process";
import { pushHistory } from "../lib/context.js";

export const applyCmd = new Command("apply")
  .argument("[path]", "manifest path", "infra/manifests")
  .description("Apply manifests via kubectl")
  .action((path) => {
    console.log("Applying manifests from", path);
    try {
      execSync(`kubectl apply -f ${path}`, { stdio: "inherit" });
      pushHistory({ type: "apply", path, status: "ok" });
    } catch (err) {
      pushHistory({ type: "apply", path, status: "fail", error: String(err) });
      console.error("kubectl apply failed");
    }
  });
Path: rd-agent/commands/chat.js

javascript
import { Command } from "commander";
import readline from "readline";
import { callGemini } from "../lib/gemini-client.js";
import { pushHistory } from "../lib/context.js";

export const chatCmd = new Command("chat")
  .description("Interactive agent chat")
  .action(() => {
    const rl = readline.createInterface({ input: process.stdin, output: process.stdout });
    rl.setPrompt("> ");
    rl.prompt();
    rl.on("line", async (line) => {
      const res = await callGemini(line);
      console.log(res);
      pushHistory({ type: "chat", prompt: line, result: res });
      rl.prompt();
    });
  });
6. ตัวอย่าง E2E test stub — e2e/check-deploy.test.js
Path: rd-agent/e2e/check-deploy.test.js

javascript
// Simple Node.js test using child_process
import { execSync } from "child_process";

try {
  const out = execSync("kubectl get pods -n default --no-headers", { encoding: "utf8" });
  console.log("Pods:\n", out);
  // Basic assertion: at least one line
  if (!out.trim()) throw new Error("No pods found");
  process.exit(0);
} catch (err) {
  console.error("E2E check failed:", err.message);
  process.exit(2);
}
Run tests

bash
node e2e/check-deploy.test.js
7. คำสั่งสั้น ๆ สำหรับรันแบบขนาน (ตัวอย่าง)
bash
# ตั้ง GEMINI_KEY ก่อน
export GEMINI_KEY="your_gemini_key_here"

# เปิด 5 process แบบ background (ตัวอย่าง)
node rd-agent.js plan "Master planning prompt here" &
node rd-agent.js gen "Backend scaffolding prompt" &
node rd-agent.js gen "Frontend scaffolding prompt" &
node rd-agent.js gen "Scripts and manifests prompt" &
node rd-agent.js gen "E2E tests and checks prompt" &
wait
8. Quick checklist หลังรัน
ดูไฟล์ที่โผล่: infra/manifests/, .rd-agent-context.json, pkg/rancher-desktop/config/settings.ts (ถ้า agent สร้าง)

Apply manifests: node rd-agent.js apply infra/manifests

Run e2e: node e2e/check-deploy.test.js

ตรวจ settings: เปิด pkg/rancher-desktop/config/settings.ts และยืนยันค่าตรงกับ resource ที่ deploy
