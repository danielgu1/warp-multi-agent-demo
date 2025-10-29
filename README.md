# Warp Multi-Agent Demo

An interactive demo showcasing how multiple AI agents can work in parallel with dependencies and approvals in Warp terminal.

## 🎯 Features

- **3 Coordinated Agents** working on a production deployment
- **Dependency Management** - Agent 3 waits for Agent 1's approval
- **High-Risk Approvals** - Production server restart requires user confirmation
- **Real-Time Task Tracker** - Click tasks to jump to the active agent
- **Live Progress Updates** - Watch agents work in parallel panes

## 🚀 Demo Scenario

**Production API Deployment:**

1. **Agent 1: Backend Deploy** - Updates API, deploys to staging, requests approval for production restart
2. **Agent 2: Test Suite** - Runs integration tests independently
3. **Agent 3: Production Verification** - Waits for server restart, then verifies production

## 💻 Usage

Simply open `interactive-demo.html` in your browser. No build step required!

1. Type your deployment request (or use the default)
2. Click "Send" to generate the multi-agent plan
3. Click "Execute Multi-Agent Plan"
4. Watch the agents work
5. Approve Agent 1's server restart when prompted
6. See Agent 3 unblock and complete verification

## 🎨 Design

- Clean, Warp-themed dark UI
- Sidebar for agent management
- 3-pane layout for simultaneous monitoring
- Task progress tracking with completion states
- Inline approvals for high-risk actions

## 📝 Technical Details

- Pure HTML + React (via CDN)
- No build tools or dependencies
- Fully client-side simulation
- Mobile-responsive design

---

Built to explore multi-agent orchestration patterns in terminal environments.
