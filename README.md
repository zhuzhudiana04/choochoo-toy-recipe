mkdir bk7258-ai-toy-recipe
cd bk7258-ai-toy-recipe
git init
cat > README.md << 'EOF'
# Build a Voice-First AI Toy on BK7258  
Developer Guide for Edge-AI Interactive Devices

This guide shows how to build a conversational AI toy using the **BK7258** platform. The goal is to help hardware developers quickly prototype voice-interactive devices such as plush companions, robots, or educational toys using a single-chip Wi-Fi + MCU architecture.

The system design follows a simple model:

Device listens → sends audio to AI backend → receives response → plays voice → updates physical feedback.

---

# Overview

## What You Will Build
A Wi-Fi connected AI toy that can:

- Capture voice input from a microphone  
- Send audio to an AI backend  
- Receive and play synthesized speech  
- Maintain conversational state  
- Provide visual or physical feedback (LEDs, display, motion)

This architecture supports applications such as interactive reading toys, conversational companions, educational devices, and robotics.

## Why BK7258
- Single-chip architecture reduces hardware complexity  
- Integrated Wi-Fi and BLE  
- Suitable performance for real-time audio streaming  
- Low-power operation for always-on toys  
- Simplified BOM compared to multi-chip designs

---

# System Architecture

## High-Level Flow
